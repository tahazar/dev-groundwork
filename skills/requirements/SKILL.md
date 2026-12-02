---
name: requirements
description: Stage 1 of the development pipeline. Interview the user and write requirements.md with numbered EARS acceptance criteria for a feature. Use when starting a new feature or a change larger than one sentence.
argument-hint: <feature-name> [brief description]
arguments: [feature]
---

# Stage 1: requirements for `$feature`

Output: `<specDir>/$feature/requirements.md`, from
`${CLAUDE_PLUGIN_ROOT}/templates/spec/requirements.md`. Read `specDir` from
`.groundwork/config.json`; if the file is missing, ask the user to run
`/dev-groundwork:setup` first.

`$feature` is a short kebab-case name. It appears in test tags, so keep it
stable.

## 1. Read before asking

Read the request ($ARGUMENTS), the project's CLAUDE.md, and the code the
feature touches. Do not ask what the code already answers.

## 2. Interview

Use the AskUserQuestion tool. Ask about the hard parts, not the obvious
ones: edge cases, failure behavior, what happens to existing data or users,
limits, and what is out of scope. Keep going until each criterion below
could be tested without asking the user again.

## 3. Write the criteria

- One EARS sentence per criterion, with an ID: `- **AC-1** When ...`.
- Each criterion is observable from outside the code: an output, a state
  change, an error message, a timing. "Uses a cache" is a design choice,
  not a criterion; "returns within 50 ms on a repeat call" is a criterion.
- Each criterion names its oracle: where the expected value comes from.
  Good oracles are a measurement of a reference, a stated rule from the
  real world or the domain, a number the user set, or a rendered or
  recorded output a person has approved. The code under test, and data
  the code itself reads, are never the oracle: a test that takes its
  expected value from them can only show the code agrees with itself.
- Write criteria for what the user sees, hears or feels, not only for the
  mechanism. "The hole in the glass shows whatever casts the shadow on
  it" is a criterion; "the hole camera looks along the view ray" is a
  design choice.
- List the effects a user perceives together and add a criterion that
  each pair agrees: a shadow and what shows through a hole in it, a swing
  and where the struck thing flies, a footstep and its sound, a new
  material and the look already decided for that place.
- When the goal is to match a reference (another product's timing or
  feel, a published benchmark), also start
  `<specDir>/$feature/scorecard.md` from
  `${CLAUDE_PLUGIN_ROOT}/templates/spec/scorecard.md`: one row per
  measurable property, with the reference value, its source and a
  tolerance. The score shows progress toward the reference; criteria
  still decide what is done.
- Include at least one criterion for bad input or failure (EARS "If ...,
  then ...").
- Put anything the user does not want built under "Out of scope".
- Questions you could not resolve go under "Open questions" with an owner.
  Do not guess an answer.

## 4. Decisions made later

A decision the user makes after approval, in review or mid-task, is added
here as a new criterion (or under "Out of scope"), with the date and the
user's words. A decision kept only in a chat or in notes has no test and
is easy to lose.

## 5. Gate

Show the user the criteria and ask for approval. On approval, set
`- Status: approved (<date>, by <user>)`. Do not start research until the
criteria are approved.
