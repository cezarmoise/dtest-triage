# Apply a PR agent's triage report (run in ~/github/dtest-triage)

Input: `/home/cezar/.cache/claude/dtest-triage-inbox/<branch>.json`, written by a removal PR agent (pr.md step 6,
review.md step 6). It arrives as a prompt "Triage report from <branch> …", or `/weekly` finds it in the inbox.
Format: `scripts/removal.py` docstring (`feedback`). The agent checked each item; check its evidence again before
writing (the agent can be wrong too). Wrong item → skip it, say why in the reply.

1. `git pull --rebase -q`; `python3 scripts/removal.py feedback <file>` prints `OK` (else tell the agent:
   `herdr agent prompt rm-<branch> "<errors>"`, or the user if it's gone). A copy in `…/inbox/done/` for the
   same branch → apply only the items it lacks (reports are rewritten whole).
2. Per item, edit the test's entry in `analysis/<module>.json` (`<Class>::<test>`), rubric and tags as in
   `.claude/skills/analyze/prompt.md` steps 5-7:
   - `kept` (no `gap`): the test stays in dtest. Set `"kept": {"pr": <pr>}`; its duplicate → `partial` (note = the gap) or
     dropped; `reason` starts `Kept in scylla-dtest#<pr>: <why>.`; decision YELLOW for now (step 3 re-decides).
     `jira` stays. Exception: a copy that stays only because its base class's test stays (inherited) and is still
     fully covered by it: no `kept`, decision per the rubric, say so in the reply.
   - `kept` with `"gap": true` (removing it would leave a gap; the agent dropped its commit): set
     `"kept": {"pr": <pr>, "gap": true}` (no PR: `pr` null); its cited `full` duplicates → `partial` (note = the gap);
     `reason` starts `Kept in scylla-dtest#<pr>: removing it would leave a gap: <gap>.` (no PR: `Kept out of removal
     branch <branch>: …`), then the old reason's other facts; decision YELLOW (`check_analysis.py` enforces it; no
     step 3). `jira` stays.
   - `dup`: replace/add that duplicate (`none` → drop it). No `full` duplicate left → decision per the rubric.
   - `claim`: fix the statement in `reason`/`issues`/`description`.
   - `issue`: add it to `issues`, and its `Bug:`/`Note:` mention to `reason`.
   - `followup`: nothing to edit; goes in the reply.
   An entry with `review` (dev verdict): its decision is final, fix only the text.
3. Re-analyze the `kept` tests without `gap`: one general-purpose subagent per module (wait for it): `Read
   /home/cezar/github/dtest-triage/.claude/skills/analyze/prompt.md and follow its "Update mode" for {MODULE} =
   <module> with these trigger lines: <module> <Class::test> KEPT #<pr>` (one line per kept test).
4. `python3 scripts/check_analysis.py <modules>`; `git commit -m "analysis: report <branch>" analysis/`; push (CLAUDE.md
   commit rule). Then `mkdir -p …/inbox/done && mv <file> …/inbox/done/<branch>.json`.
5. Jira of `kept` tests: `python3 scripts/jira_sync.py <keys>` (dry run, after the push) prints `<key> CLOSE Won't
   Fix` with the reason as the comment (SKIP = the key also has a RED test: leave it, report; nothing = already
   closed, e.g. by the agent for a gap). Hand the user `!
   python3 scripts/jira_sync.py --apply <keys>` (auto mode blocks Jira writes); /weekly closes leftovers.
6. Reply: per item what changed (decision changes first: RED → GREEN/YELLOW, gaps, its Jira issue → Won't Fix), skipped
   items and why, `followup` items for the user.
