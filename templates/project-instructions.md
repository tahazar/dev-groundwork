## Development pipeline (dev-groundwork)

Plugins and hooks may not load here. These rules apply through these
instructions, and CI enforces the ones marked (CI).

- Size the change first. One sentence: write the test first and watch it
  fail. A bug or failing check: find the root cause before changing code.
  Larger work: numbered acceptance criteria approved by the user, then a
  design, then failing tests tagged `[<feature> AC-n]`, then code.
- Each criterion names its oracle: where the expected value comes from
  (a measurement, a stated rule, a number the user set, an approved
  output). Never the code under test or the data it reads.
- Criteria cover what the user sees, hears or feels, and each pair of
  effects perceived together.
- Each test has a known-bad case it rejects and a known-good case it
  accepts. A test that asserts nothing fails.
- Stop after two failed fixes. Write down what they ruled out and start
  fresh, or hand a design problem to the user.
- Before review of anything visible, run it at full speed and look.
- Never weaken a check to pass it (CI: `detect_workarounds.py`).
- Every approved criterion has a tagged test (CI: `check_ac_coverage.py`).
- Say "passes" or "fixed" only after running the command, and quote it.

Checks: `<command that runs the project's checks>`
Specs: `<specDir>/<feature>/`
Project rules: `.groundwork/project-rules.md`
