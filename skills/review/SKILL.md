---
name: review
description: Stage 6 of the development pipeline. Review a feature's diff in a fresh context against its acceptance criteria, design and project rules, and run the mechanical checks for test-gaming workarounds. Use when implementation is complete, before opening or merging a pull request.
argument-hint: <feature-name> [base-ref]
arguments: [feature, base]
---

# Stage 6: review `$feature`

Base ref: `$base`, or the repository's default branch (`origin/main`) if
none was given.

## 1. Mechanical checks

```bash
python3 ${CLAUDE_PLUGIN_ROOT}/scripts/detect_workarounds.py --base <base>
python3 ${CLAUDE_PLUGIN_ROOT}/scripts/check_ac_coverage.py $feature
```

Run the project's full checks too (the `onCommit` command in
`.groundwork/config.json`). Each failure is blocking.

Run each test that depends on timing, randomness or concurrency three
times. All three must pass; a test that passes some of the time is
reported as flaky with its pass count, and debugged, not retried until
green.

## 2. Watch it as the user would

For a change people see, hear or feel (a page, a game scene, an
animation, a sound), look at the result before any review:

- Run it at full speed, with sound, in its real lighting and data.
- Capture the frames or output each criterion is about, and crop and
  enlarge the area the change affects across those frames, in order.
- Check each pair of effects a user perceives together (a shadow and
  what shows through it, a swing and where the struck thing flies, a
  footstep and its sound) against the criteria.
- List anything that looks wrong even if no criterion covers it, and
  tell the user before they find it.

Keep the captures with the review report.

## 3. Fresh-context review

Write the diff to a file, so the reviewer can read it without a shell:

```bash
mkdir -p .groundwork/state && git diff <base>...HEAD > .groundwork/state/review.diff
```

Run the `code-reviewer` agent. Give it:

- the path to `.groundwork/state/review.diff`;
- the paths to requirements.md, design.md and `.groundwork/project-rules.md`;
- the project's review guide if it has one (for example `REVIEW.md`);
- the captures from step 2, if any.

Do not give it this conversation or your reasoning about the change. The
reviewer can read files but not edit them or run commands, so it reports
and you act.

## 4. Act on findings

- Fix blocking findings at the cause and re-run the checks.
- For a finding you believe is wrong, tell the user why instead of
  changing code to silence it.
- List non-blocking findings for the user; fix only the clearly correct
  ones.

## 5. Gate

Every claim in the report rests on a command run in this session: quote
the result (exit code, test counts), not "should pass". A subagent's
"done" is checked against the diff before it is repeated.

Report: check results, each blocking finding and what was done, and any
`groundwork-allow` reasons the workaround check printed. When everything
passes, tell the user they can remove the test lock
(`! rm .groundwork/state/tests-locked`) and open or merge the pull request.
