---
name: weekly
description: Weekly triage update - refresh Jenkins/dtest/scylla, mark deleted tests, recheck tests affected by new dtest commits, closed issues or scylla ports, analyze new tests, close Jira issues of deleted or no-longer-RED tests. Use when asked for the weekly update/refresh or "what changed in dtest".
---

Run from `~/github/dtest-triage`. `$T` = `~/.cache/claude/<session-id>`.

1. Sync: `git uu && git -C ~/github/scylla-dtest uu && git -C ~/github/scylladb uu && git -C
   ~/github/scylla-manager uu` (alias: checks out the main branch, fast-forwards it from upstream, pushes to
   origin), then `scripts/refresh.sh` (Jenkins CSVs, fetch dtest `next` + scylla `master`, `gen_data.py`; takes
   minutes). Auth/login errors, dirty tree or diverged branch → ask the user to fix. `gen_data.py` also moves analysis
   `<dtest file>.py:N` refs to the new dtest rev and prints `check <file>:<old> → <new>` for refs that pointed at
   changed/deleted code: the entries citing them get rechecked in step 5 (notes about removed code), even if
   `delta.py` doesn't list them.
   Commit: `git add jenkins data cache && git commit -m "data: refresh <date>"`, then
   `git commit -m "analysis: line refs <date>" analysis/` if it changed.
2. `python3 scripts/delta.py --apply > $T/delta.txt`. It writes DELETED entries and bumps the revs of modules with
   nothing else to recheck. Line 1: `# dtest_rev <D> scylla_rev <S>`; the rest: `<module> <key> <KIND> <detail>`
   (kinds in the script docstring). Many DELETED in one module = suspect (rename/move): check before committing
   `git commit -m "analysis: delta <date>" analysis/`.
3. MOVED: the test was renamed or moved (detail = new `file::Class::test`). Move the entry to the new key (same
   module: rename the key; other module: copy it there if that module has data and set the old one DELETED with
   `deleted.sha` = the commit, plus `commits["<sha:10>"] = "Deleted the test: <subject>"`) and recheck it as
   CHANGED; tell its subagent the entry's `file.py:N` refs are still at the old dtest rev (`gen_data.py` skips
   tests gone at the new rev) and must be moved to the new lines. `--bump` the old module if it has no other lines.
   Whole file renamed (all its tests MOVED to one new file): `git mv analysis/<old>.json analysis/<new>.json`, fix
   `file` and the keys, `--bump` it, rerun `delta.py <new module>` and recheck what it reports.
4. Before spawning: one helper change hitting many modules (tree-wide refactor) → read its diff yourself. If it can't
   change what tests check (logging, renames, timeouts), drop those HELPER lines, `--bump` modules left with
   no lines, and say so in the reply.
5. Recheck: one background general-purpose subagent per module (modules run in parallel; within a module, chunks of
   ≤10 tests one at a time, they write the same file):
   `Read /home/cezar/github/dtest-triage/.claude/skills/analyze/prompt.md and follow its "Update mode" for
   {MODULE} = <module> with these trigger lines: <lines>`.
   As each finishes: `python3 scripts/check_analysis.py <module>`, the analyze skill's step 4 checks, then
   `python3 scripts/delta.py --bump <D> <S> <module>` and `git commit -m "analysis: weekly <module>" analysis/<module>.json` (only that file: others are in progress).
6. New tests: `python3 scripts/pending.py` → run the analyze skill (batch, skip its step 1) for those modules.
7. `python3 scripts/delta.py` should print only the header (anything left = not done).
   `python3 scripts/groups.py` must pass: map new modules / fix stale overrides in `groups.json` (CLAUDE.md "Review
   groups"), `git commit -m "groups: <what>" groups.json`.
   Then `git pull --rebase -q && git push -q`.
8. Jira: `python3 scripts/jira_sync.py` (dry run; rules in its docstring) lists issues to close: DELETED tests →
   Done, issues with no RED test left → Won't Fix, parents with all
   sub-tasks done → Done. Check
   the CLOSE lines, then run `--apply` yourself (prints nothing; a second dry run must list nothing). Blocked by
   permissions → hand the user `! python3 scripts/jira_sync.py --apply`. SKIP = key still on a RED/live test (e.g. MOVED copy): leave it open, report it.
9. Removal PRs: `python3 scripts/removal.py prs`; `new=` > 0, or `dev=` > 0 with `recorded=` < all → unhandled
   reviews: offer `/removal-prs <numbers>`. `CLEANUP` lines (closed/merged PRs): do the removal-prs skill's step 9.
   Reports of PR agents left in `/home/cezar/.cache/claude/dtest-triage-inbox/*.json` (not `done/`): apply each per
   `.claude/skills/remove-tests/feedback.md`.
10. Reply: decision changes (test, old → new, why), DELETED tests (with their previous decision), new tests
   analyzed, Jira issues closed, items for a human (MOVED, `*` ports, dropped HELPER lines, new `groups.json`
   mappings, Jira SKIP lines, report `followup` items, new RED tests without `jira`: offer to open sub-tasks per CLAUDE.md "Jira format"), removal PRs with new reviews.
