# Scorecard: <feature>

- Reference: <the product, standard or measurement ours is matched against>
- Measured by: <the test or tool that measures ours in use, and how to run it>

A scorecard tracks how close the project is to a reference it is meant to
match, one measurable row at a time. Each row is measured in use (a test
that runs the feature and records the result), never read from the
project's settings or data, because those were often set from the
reference numbers and would always match.

Rows score from 0 (outside tolerance) to 1 (within tolerance). The total
is expected to start low and rise; it is a capability measure, not a
gate. A row that stays within tolerance becomes an ordinary regression
test that must pass.

| ID | What is measured | Reference value | Reference source | Ours | Unit | Tolerance | Match (0 to 1) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SC-1 | <e.g. time from button press to the first active frame> | <value> | <file, measurement or document, with tier> | <measured> | <unit> | <+/- value> | <score> |

## History

One line per run: date, commit, total score, rows changed.

| Date | Commit | Score | Rows changed |
| --- | --- | --- | --- |
