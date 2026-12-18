# Removal PR (run by a Claude in a scylla-dtest worktree)

Input: the handoff file (worktree, branch, kind, material, Closes, Reviewers, tests). Work only in the worktree; don't touch
`~/github/dtest-triage` or the main `~/github/scylla-dtest` checkout.
`R` = `/home/cezar/github/dtest-triage/scripts/removal.py` (executable; docstring explains `strip` and `collect-diff`).
zsh: a variable holding `python3 <path>` doesn't word-split (`$R …` → exit 127): keep `R` one word.
zsh: `${v}` before a `:` (`$sha:path`, `$v:c…` are modifiers): write `"${sha}:path"`.
`V` = `$HOME/github/scylla-dtest/.venv-dtest-$(cat .python-version)/bin`.
Run ruff/pytest only through `R`, `$V/ruff` or `$V/python -m pytest` (not on `PATH`).
Your files (commit messages, PR body): in your own `~/.cache/claude/<your session id>/`, named after the branch
(`<branch>.body.md`, `<branch>.msg`), never in the handoff's folder (other agents of the same handoff write there
too). zsh has noclobber: overwrite with `>|` or the Write tool (also inside loops: a `>` on the 2nd pass fails).
Heredocs: `<<'EOF'` (unquoted, backticks in Markdown run as commands). Grep the repo with `git grep -I` (`test_data/`
has binary files).

1. Per test, in the handoff order, one commit each:
   a. `R strip <module>::<Class>::<test>`: removes it where it's defined (`defined_in` if inherited) with its
      decorators, drops imports it made unused, formats. A failure explains itself: fix it or ask the user.
   b. `candidates` = defs nothing references anymore. Strip the ones that only served this test, in this same commit
      (`R strip <file>::<Class>::<name>` or `<file>::<name>`), and repeat on the new candidates. Keep generic code
      under `tools/` (list it in the PR body as dead but kept) and parameters of sctool/CLI wrappers.
      `possible candidates`: the other references are in files with their own same-named def. Check they don't
      reach this one (no import, no subclass), then strip with `--force`.
      `still referenced` = in use: keep it (`--force` only when the hit is an unrelated same-named def).
      Helpers shared with a sibling PR's tests (handoff Notes): keep, even if dead after this PR; once the sibling
      merges, drop them here (step 7). Last test of the file gone → `git rm` the file in this commit, and `git grep`
      its name (CI lists, docs).
   c. Message file (`git commit -F`):
      - subject `<file stem>: remove <test>` (e.g. `alternator_tests: remove test_x`);
      - body wrapped at 72 (URLs, identifiers may run over), from the material:
        covered: `Covered by <repo> <test id>: <what it checks>.` with the permalink on its own line. Cite the
        closest test (same flow, counts, cluster shape), not just one that touches the feature: reviewers check
        (#7850: 5 of 8 citations wrong). Then what the dtest checked that the duplicate doesn't (the body's gap
        for this test, if any: the message is the durable record, the body isn't), and other facts from the
        reason (bug, slow, params running the same check).
        bug: what's wrong (the `bug` issue) and why fixing it isn't worth it (reason). Say exactly what it never
        checks; not "can't fail" (it still fails on errors, crashes, log errors at teardown). A scylla bug behind
        it: name the issue (scylladb/scylladb#N), not open fix PRs (they change; list them in the body, #7918).
        other: why it's obsolete or low value, with the evidence (commit, PR, issue).
        Removed helpers: `It was the last user of <X>, drop it.`
      - no Jira keys, no Co-authored-by, no Signed-off-by.
   d. `PATH=$V:$PATH git commit -q -a -F <file>` (the pre-commit hook runs ruff from PATH; never `--no-verify`).
      Hook rewrote files → `git add -u`, commit again.
2. Check:
   - `R collect-diff <every test of the handoff>` prints `OK`. Unexpected removals (a test inherited elsewhere, a
     shared helper) → stop and ask the user.
   - `git log --oneline upstream/next..HEAD`: one commit per test. `git diff --stat upstream/next...HEAD`: deletions
     (plus rewritten import lines).
   - Labels: `backport/none` only (agreed with the devs: test removals are never backported), and
     `area/test_efficiency` (marks the triage PRs: `removal.py prs` lists ours by it).
   - Review your own work as a skeptical reviewer would, from the sources, not the material (it can be wrong):
     - each `git show <commit>`: only the test and its own helpers go; no orphaned comments, decorators or blank
       lines; nothing else touched.
     - every claim of every message: open each permalink and read the cited test/code at that sha: it exists,
       the lines match, it checks what the message says (same scenario, real assertions). Bug claims: the cited
       lines show it. Facts (PRs, issues closed, gating, durations) hold.
     - what depends on the removed tests: `git grep` their names and markers (the ones few tests carry) in the
       whole repo, incl. `Jenkinsfile`, `*.groovy`, `*.yaml`, `pytest.ini`, `conftest.py`, docs. A CI stage that
       selects them (e.g. `-m dtest_smoke bootstrap_test.py`) would collect nothing, or less than it expects.
     - dead branches: helpers the removed tests called with their own argument values (`node_action="stop"`,
       `change="update"`): `git grep` the remaining callers; branches, helpers, parameters and default fallbacks
       only those values reached go in one last commit `<file stem>: drop dead code of <helper>` (not for helpers
       shared with a sibling PR). A kept twin of a removed test (ascending/descending, with/without X): its
       docstring and parameters must still be true once its twin is gone (#7843).
     - open PRs touching the same tests: `gh pr list -R scylladb/scylla-dtest --state open --search <file name>
       --json number,title,labels,files`. One changes a removed test → name it in the body; it has backport labels
       → ask the user: it should merge first, then rebase (#7842).
     - Independent reviews (they catch coverage gaps the self-review misses): subagents (Agent tool), in
       parallel, in this worktree; each gets the branch, `B=$(git merge-base HEAD upstream/next)` and the material
       path, returns findings only (no edits, commits or pushes):
       - CodeRabbit deep, only if `git diff --shortstat $B` has insertions: `coderabbit:code-reviewer` agent,
         `coderabbit review --agent --deep --committed --base-commit $B --context <material>`. A diff without
         added lines gets no file review, `--deep` or not ("No fresh detailed file review was performed", 0
         findings: not reviewed, not a clean pass). Not authenticated → ask the user.
       - Coverage (`general-purpose`; give it the commits, not your conclusions): every claim of every message
         checked at the cited sha (the test exists, the lines match, it checks what the message says), and per
         removed test, whether the cited duplicates check its scenario and assertions under the same conditions
         (`/home/cezar/github/dtest-triage/.claude/skills/analyze/prompt.md` step 5): lists wrong or unsupported
         claims and every gap (what only the removed test checked).
       Every finding: check it in the sources; real → fix as below (a removed test that is not really covered →
       step 2a); an accepted trade-off → it goes in the body's gaps. Fixed something → run that review again.
     Wrong or unsupported claim → fix it: code → `git commit --fixup=<sha>`; message → `git commit --allow-empty -F <file>`, file =
     `amend! <old subject>`, blank line, new message (`-F` can't go with `--fixup`); then
     `GIT_SEQUENCE_EDITOR=true git rebase -q -i --autosquash $(git merge-base HEAD upstream/next)`. No real
     coverage → step 2a. CI needs the test → stop and ask the user before pushing.
2a. Gap: removing the test leaves something untested: the cited duplicates miss its main scenario or assertion (check
   in the sources what only it checks), or runs it under other conditions (tablets vs vnodes, skipped in release,
   an early return, one node instead of a cluster, outside gating: prompt.md step 5). A smaller difference (an extra
   restart, a check of a side effect) isn't a gap: it goes in the body's gaps. Unsure → ask the user.
   Only gap = it's the last `next_gating` test of a scenario: ask the user whether to move `@pytest.mark.next_gating`
   to a kept test running the same flow (then remove it), or (slow, unique) to replace its mark with
   `@unmark.next_gating  # <why it stays>` (#7916) instead of removing it; either is its own commit, named in the body.
   Any other gap → keep the test, without asking (a test with a dev verdict, `review` in the material: ask):
   - drop its commit as in `/home/cezar/github/dtest-triage/.claude/skills/removal-prs/review.md` step 3b (rebase
     `--onto`, restore helpers later commits removed, fix their messages), then step 2's checks on the remaining
     tests. None left → don't push or open a PR (steps 3-5); go on with Jira and the report.
   - PR already open: `git push --force-with-lease origin <branch>`; body: the test out of the table, counts, gaps,
     helpers and `Closes:`, a `### Kept` section: per test, one line with the gap.
   - Jira, once the PR number is known (no PR: name the branch): its key is on the handoff's `Closes:` line and every
     handoff test with that key was kept → note file (Write tool, `<branch>.<key>.note` in your folder):
     `Kept in scylla-dtest#<n>: removing <module>::<Class>::<test> would leave a gap: <gap>`; then
     `python3 /home/cezar/github/dtest-triage/scripts/jira_sync.py --wont-fix --note "$(cat <note file>)" <key>`
     (dry run: `<key> CLOSE Won't Fix`), then the same with `--apply`. Blocked by permissions → ask
     the user in the pane to run it with `!`. Other keys (shared with tests still removed or outside the PR) stay
     open: `/weekly` closes them once the analysis is updated. Either way, the key leaves the body's `Closes:`.
     Kept and fixed in the same PR: same Jira step, close Won't Fix (the issue is about removing the test); the note
     says the PR fixes it. Don't leave it open until the merge.
   - Report it (step 6, `kept` with `gap`), plus a `followup`: what to add to scylla `test/` before the test can go.
   - The PR goes on with other tests and the kept test is in a touched file: add to its docstring why it stays (what
     only it checks, the bug it found), in its own commit: the cover letter isn't kept after the merge (#7843).
     Several followups: ask the user to open one SCYLLADB Jira item for them, and name it there and in the body.
3. `git push -u origin <branch>` (origin = cezarmoise fork; never a bare `git push`).
4. PR body file (Markdown):
   - 1-2 sentences: what is removed and why; "One commit per test; each message names the covering test with a
     permalink." (adapt for bug/other).
   - Table `| dtest | avg | covered by |` (or `| dtest | avg | why |`), tests as `<file stem>::<test>`, avg = the
     material's average duration: reviewers weigh the saved time against the lost coverage (#7842).
   - Gaps worth a look: minor differences only (step 2a), from notes/reasons. A lost check or mode is a gap: step 2a.
     Each says why it's low risk, with evidence (the scylla code path is shared, a kept test covers it in gating):
     a bare list invites "have we looked?" (#8067).
   - Removed helpers and dead-but-kept code.
   - One `Closes: <key>` line per key of the handoff's Closes, except keys of kept tests.
   - This section, verbatim (what `/removal-prs` needs from a review):
     ```
     ### For reviewers
     Please give a verdict per test, as an inline comment on its commit or in your review:
     - **remove**: the cited test covers it. Approving the PR means remove for every test you didn't comment on.
     - **keep**: say what only this test checks, and what to do instead if anything (fix it, move it out of gating,
       keep it until scylla has test X). Its commit is dropped here and the follow-up gets its own PR.
     - Point out a wrong citation or claim and we'll fix it.

     A review that only requests changes isn't a verdict, so please approve once you're satisfied. Your verdict is
     final: a kept test won't be proposed for removal again.
     ```
   - Sections of `.github/pull_request_template.md`. Testing: tick only what ran: pre-commit ruff, `pytest
     --collect-only` of the whole repo before/after (N tests / M items gone, nothing else); "No Jenkins run"
     unticked. Pre-checks: the backport line ticked and reworded "I added the backport/none label (test removals
     aren't backported)" (the template text reads as "all branches", #7920), no debug code ticked, `test/tablets` /
     `test/no-tablets` not needed.
   Check the body like the messages (step 2): every claim, link and table row.
   Devs from history: the handoff Reviewers are mostly team leads; add 1-2 devs who know the code (per feature or
   test file, ≤ 4 in all). Candidates: authors of the covering tests (`git log --format='%h %an %ad' --date=short
   -- <file>` at the latest upstream of `~/github/scylladb` / `~/github/scylla-manager`, read-only), of the feature
   code those and the dtest test exercise, and of the dtest test's own commits (skip ports and mass refactors).
   Rank by number and recency of commits; only people with a commit in that repo in the last 6 months
   (`git log --since=6.months --author=<name> -1`). Login: `gh api repos/scylladb/<repo>/commits/<sha> --jq
   .author.login`. Never: cezarmoise, pehala, jsmolar, yarongilor, bots, swasik, nyh (dropped from the reviewers at the owner's request).
   `gh pr create -R scylladb/scylla-dtest --base next --head cezarmoise:<branch> --title "<title>" --body-file <file>
   --reviewer scylladb/dtest-maintainers[,<handoff Reviewers>][,<devs from history>] --assignee cezarmoise --label
   backport/none,area/test_efficiency` (the team, the review group's leads from groups.json and the devs from
   history, nothing else; not a draft: the owner wants reviewers at creation). Error (e.g. HTTP 504) → `gh pr list -R scylladb/scylla-dtest --head <branch> --state all` before
   retrying. Title like `alternator_tests: remove tests covered by test/alternator` or
   `manager tests: remove tests covered by scylla-manager integration tests`.
5. `gh pr view <n> -R scylladb/scylla-dtest --json commits,reviewRequests,labels` matches (a bot may add others,
   e.g. `P3`: fine); Jira of tests kept for a gap (step 2a); reply with the PR URL and one line per test. Leave the
   worktree in place.
6. Report back to the triage whatever the material got wrong, so the analysis gets fixed (it would select the
   same test again). Also later in this session, whenever the PR changes (user requests, reviews). Report
   `/home/cezar/.cache/claude/dtest-triage-inbox/<branch>.json` (`mkdir -p`; rewrite it with every item, old and
   new), format in `R`'s docstring (`feedback`); `R feedback <file>` prints `OK`. One item per fact:
   - `kept`: a handoff test you didn't remove (why, evidence). Kept for a gap (step 2a): `"gap": true`, text = the gap
     (what only this test checks), that its commit was dropped, and the Jira key closed Won't Fix or left open (why);
   - `dup`: a cited duplicate that doesn't cover it (`coverage: none`/`partial`), or a better one you cited;
   - `claim`: a wrong fact in reason/issues (scylladb#6022 is about decommission, not removenode);
   - `issue`: a bug/note found in the test that the material lacks;
   - `followup`: work left (a scylla `test/` test to add before a kept test can go).
   Evidence = permalinks, shas, issue links. Wording fixes of your own messages aren't items. Nothing → no report.
   Then send it: `herdr agent prompt <handoff Report to> "Triage report from <branch> (PR #<n> | no PR): <what you
   did, one line per kept test: commit dropped, Jira key closed or left open>. Read <file> and apply it: follow
   /home/cezar/github/dtest-triage/.claude/skills/remove-tests/feedback.md."` (no `--wait`).
   `agent_blocked` → `herdr agent wait <pane> --until idle --until working --timeout 600000`, retry once. No
   `Report to`, or it fails → say so in the reply: the file waits in the inbox for `/weekly`.
7. Sibling PRs (handoff Notes) merging while this one is open: rebase on `upstream/next`, resolve, and in a new
   commit drop the helpers now dead here (step 1b) or the whole file if no test is left; don't leave it to a
   follow-up (reviewers ask for it). `git push --force-with-lease origin <branch>`, then a PR comment saying what changed.
