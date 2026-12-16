Triage dtest tests in module `{MODULE}` (file path = `file` in the data JSON) — decide keep / second opinion / remove.

Inputs:
- dtest repo: /home/cezar/github/scylla-dtest. Read code at `upstream/next` (`git show upstream/next:<path>`, path = `file` in the data JSON), not the working tree.
- Generated data: /home/cezar/github/dtest-triage/data/{MODULE}.json — tests in scope (class, name, line range,
  Jenkins stats, last 50 builds per job, per-job breakdown in `stats.by_job`, function-level commits with PRs) + file-level commits.
- Scylla source: ~/github/scylladb (read-only). Read it at `upstream/master` (`git -C ~/github/scylladb grep ... upstream/master -- test/`,
  `git show upstream/master:<path>`), not the working tree. Unit/cluster tests in `test/` (cluster, cqlpy, alternator, boost, nodetool, rest_api, ...).
- `manager_*` modules: also scylla-manager, ~/github/scylla-manager (read-only) at `upstream/master`.

Tests to analyze: {TESTS} (`all` = every test in the JSON `tests` list; otherwise only these `Class::test` keys).

For EACH of those tests:
1. Read the test + helpers/fixtures it uses. Origin: the function history may stop at a refactor
   (e.g. "port to pytest"); find the real origin in file-level commits / `git log -S'<name>' upstream/next`.
   The `pr` in the data JSON can be wrong (a later PR containing the commit, e.g. the pytest port); verify it.
   Read origin commit + PR (`gh pr view <n> -R scylladb/scylla-dtest --json title,body`) and any linked scylla issue.
2. Description: what scenario, what is asserted, which scylla bug/feature it guards. 2-5 sentences.
3. Commit summaries: for each function-level commit, 1 line on what it changed IN THIS TEST
   (read `git show <sha> -- <path>`). Mark pure formatting/tree-wide commits as "formatting".
   For file-level commits not in the function list, only summarize those that affect this test's behavior
   (helpers, fixtures, class marks); skip the rest.
4. Relevance: is the behavior still in scylla? grep scylla for the feature, config options, REST/nodetool
   commands, log messages the test relies on. Note feature removals/replacements (e.g. vnodes vs tablets).
   "The setup of bug X can't happen anymore": check current defaults too (table audit, on by default since 2026.2,
   creates an NTS `audit` keyspace on every cluster: #8047).
5. Duplicates: search scylla `test/` for tests covering the same scenario
   (`git -C ~/github/scylladb grep -il dtest upstream/master -- test/`, `git -C ~/github/scylladb log --grep=<keyword> upstream/master`,
   keyword grep in test dirs).
   Also check other dtest files for overlapping tests. Say full / partial / none, with paths::test names.
   `duplicates.path` formats (scripts parse them): scylla `test/<path>::<test>`, dtest `<file>.py::<Class>::<test>`
   (no repo prefix), manager `scylla-manager@<short sha> <path>::<test>`, other repos `<org>/<repo>:<path>::<test>`.
   `full` only if the duplicate runs the dtest's code path under the same conditions; read its setup, not just its
   steps: tablets vs vnodes (`test/cluster` creates keyspaces on tablets unless the test opts out; tablets skip
   cleanup and other vnode-only paths), build mode (error-injection tests skip release; the dtest runs in release),
   cluster shape (cqlpy and boost run on one node: no RF>1, no non-replica coordinator, no cross-node reads or
   paging), early returns or skips in the code it calls. A mismatch → `partial`, note = what it misses.
   It must also assert something: a cited test whose expected result is empty (a string key compared with a
   number, #7843) or that only checks for no error covers nothing.
   Gating: a `next_gating` dtest whose only cover is outside gating (another dtest's `dtest_full`) or a scylla test
   with another cluster shape → `partial` (note: the gating coverage it takes away).
6. Decision (one per test function, all params together):
   - RED: scylla test fully covers same scenario; tested feature/option/cmd removed; flaky + low-value assertion;
     slow + redundant (covered elsewhere, incl. other dtests); tests Cassandra-only behavior.
   - YELLOW: partial overlap, unsure relevance, thin evidence.
   - GREEN: unique coverage of live behavior.
   Tests CI depends on are GREEN whatever their coverage, reason starting `Smoke test:` + the dependency (the
   `dtest_smoke` tests: the Jenkinsfile PR CI fallback runs `-m dtest_smoke bootstrap_test.py`).
   Harness/driver-only tests stay YELLOW. cqlsh tests copied in scylla-cqlsh / cqlsh-rs are `partial` (YELLOW):
   their CI doesn't run on scylla core PRs, and dtest also covers the cqlsh packaged with scylla (fruch, #7961);
   full only once scylla `test/` runs them.
   `manager_*` tests: scylla-manager integration tests against real Scylla count as scylla tests (full → RED);
   service-level ones with a mock runner are partial. Integration tests call service methods, not sctool or the
   SM API, so the dtest is the only end-to-end path: a dtest that is the last to run an sctool command
   (`sctool backup validate`) or to check a status cloud alerts on (healthcheck TIMEOUT) is partial
   (Michal-Leszczynski, #7842). Path: `scylla-manager@<short sha> <path>::<test>`.
   Every YELLOW/RED needs concrete evidence (paths, shas, issue links). Don't guess — if unsure, YELLOW.
7. Issues found in the test or its helpers (class-level issues apply to every test of the class): list each in
   `issues` as `{"kind", "tag", "ref", "text"}` (ref = file:line, sha or issue link; text ≤ ~25 words), and mention
   it in `reason` as "Bug: ..." / "Note: ...". `issues: []` if none.
   - kind `bug` = the test checks less than it claims. A bug downgrades GREEN to YELLOW (YELLOW/RED keep theirs).
     A bug never makes RED: if the claimed scenario isn't covered elsewhere, YELLOW, even if what it still checks is.
     Tags: `cant-fail` (assert can't fail, errors swallowed, result ignored), `check-disabled` (commented out,
     unreachable, gated off), `weak-check` (too loose to catch the target bug), `wrong-scenario` (setup/params
     don't exercise what it claims), `never-runs` (not collected, always skipped, empty loop), `log-check-off`
     (`allow_log_errors=True`, ignore patterns hiding real errors), `other`. A mark/filter that still disables
     the test or a check (non-strict xfail on a fixed bug, always-firing skip) is a bug; an inert one is a note.
   - kind `note` = anything else; doesn't change the decision. Tags: `dead-config` (unused option, e.g. `start_rpc`,
     `experimental_features=['cdc']`), `stale-mark` (skip/xfail/require/unmark on a closed issue), `stale-comment`
     (docstring, comment, misleading name), `dead-code`, `redundant-param`, `slow` (fixed sleeps, avoidable
     restarts), `open-issue` (references/catches an open bug), `cosmetic` (typo, assert message), `limited-check`
     (checks less than it could but still catches its target), `other`.
   Not issues: coverage overlap, pass rate, runtime, gating or porting suggestions.
   Name the exact helper (name + file:line) when judging assertion strength; similar helpers may differ
   (e.g. `==` vs `<=`). "Can't fail" claims must hold for the code actually called by that test.

Write /home/cezar/github/dtest-triage/analysis/{MODULE}.json, schema:
```json
{
  "file": "<path>",
  "analyzed_at": "YYYY-MM-DD",
  "scylla_rev": "<git -C ~/github/scylladb rev-parse --short upstream/master>",
  "dtest_rev": "<git -C ~/github/scylla-dtest rev-parse upstream/next>",
  "tests": {
    "<Class>::<test>": {
      "description": "...",
      "origin": {"sha": "...", "date": "...", "pr": 123, "summary": "..."},
      "commits": {"<sha>": "1-line summary"},          // function + relevant file-level commits
      "relevance": "...",
      "duplicates": [{"path": "test/cluster/test_x.py::test_y", "coverage": "full|partial", "note": "..."}],
      "decision": "GREEN|YELLOW|RED",
      "reason": "1-3 sentences, cite evidence; + found issues/bugs",
      "issues": [{"kind": "bug|note", "tag": "cant-fail", "ref": "x_test.py:123", "text": "..."}]
    }
  }
}
```
If the file already exists, load it and add/replace only your tests; keep the other entries and its
`scylla_rev`/`dtest_rev` (`scripts/delta.py` bumps them once every test is checked against the new revs).
When replacing an entry, keep its `jira` field exactly as it was (the test's Jira issue; never add, change or drop it).
An entry with `review` holds a developer's verdict from a removal PR review (final): keep `review`, `decision`
and the `Per <name> ...` part of `reason` exactly; update the other fields as usual (add new issues, but they don't
change the decision).
A `reason` starting `Per <name> <url>: it covers <tests> (removed in #<n>)` marks a test a dev-accepted removal relies
on: keep that part; it can't be RED (`check_analysis.py` fails), at most YELLOW.
Write it after every few tests (valid JSON each time), so progress survives interruption.
Do not modify any repo other than writing that file; do not commit. Scratch files/scripts only in your own
`mktemp -d`; never run or reuse existing files in /tmp (old runs left scripts there that overwrite analysis files).
Reply with a short table: test, decision, reason.

## Update mode

When given trigger lines from `scripts/delta.py` (`<module> <Class::test> <KIND> <detail>`) instead of {TESTS},
recheck only those tests, starting from their existing entries. The file's `dtest_rev`/`scylla_rev` are the revs the
entries were checked at.
- CHANGED / HELPER: read `git diff <dtest_rev> upstream/next -- <file>` (and the helper's file) and the listed
  commits; add the commits that change the test's behavior to `commits`.
- ISSUE: the issue is closed; check what the test does with it (skip/xfail marks, ignore patterns, workarounds).
  The `open-issue` note must not stay: retag it (`stale-mark`, `stale-comment`, `dead-code`, ...) or drop it.
- PORTED: read the scylla commit (`git -C ~/github/scylladb show <sha>`); update `duplicates`. Key `*`: the commit
  names the module but no test; check whether it covers any of the module's tests, update only those.
- DUPGONE: a dtest test in `duplicates` (detail) is gone. Find why (its analysis entry if DELETED, else
  `git log -S 'def <test>(' upstream/next -- <file>`): moved/renamed → fix the path; deleted → drop the entry, or
  point it at what replaced it (e.g. the test the deleting commit names as covering it) if that covers the same.
  Re-decide: a RED that relied on it as `full` coverage needs another full duplicate, else not RED; this test may
  now be the only coverage of what the gone one checked (removing it would leave a gap).
- KEPT (detail `#<pr>`, from a removal PR report, not `delta.py`): the test was dropped from that removal PR because
  it isn't covered or must stay (`reason` says why). Verify that and re-decide GREEN vs YELLOW per the rubric (a
  `bug` → YELLOW); never RED. `reason` keeps its `Kept in scylla-dtest#<pr>:` start.
  `kept.gap` (any mode): removing it would leave a gap (`reason` says which): always YELLOW.
Then redo steps 4-7 as needed: drop fixed issues, add new ones, re-decide (a fixed `bug` with nothing else holding
it back → GREEN), except entries with `review` (never re-decided). Keep the other fields unless the change makes them
wrong; `jira`, `review` and `kept` always stay as is; an entry with `kept` is never RED.
Set `analyzed_at` to today.
Reply: table of test, old → new decision, what changed (or "no change").
