# Project rules

The design review checks every design against these rules. An exception
needs a written justification in the design's "Project rules check".

1. **Reuse before building.** Use or extend existing code before adding a
   new module, helper or abstraction. Research lists what exists.
2. **Simplest design that meets the criteria.** No layer, option or
   extension point that no criterion needs.
3. **Use frameworks and libraries directly.** Do not wrap them unless the
   wrapper removes real duplication.
4. **One representation per concept.** No parallel models of the same data.
5. **Tests come from acceptance criteria.** Every criterion has a test,
   written and reviewed before the code. Tests use real code and fakes of
   process boundaries, not mocks of the unit under test.
6. **Never weaken a check to pass it.** No skipped tests, suppressions,
   loosened assertions or lowered thresholds without a written reason.
7. **Errors are specific.** A failure is never reported as "not found" or
   "empty". A rethrown error keeps its cause.
8. **Sources are tiered.** A decision rests on a Tier 1 source, or a
   Tier 2 source with the gap stated. "Unverified" is an acceptable answer;
   a made-up source is not.
9. **Evidence before claims.** "Passes", "fixed" and "done" are said only
   after running the command that shows it, in the same session. A bug
   fix's test is shown failing without the fix.
10. **Tests have an outside oracle.** A test's expected value comes from a
    measurement, a stated rule, a number the user set or an approved
    output, never from the code under test or the data it reads. Each
    test has a known-bad case it rejects and a known-good case it
    accepts.
11. **A test that asserts nothing fails.** The runner fails a test that
    ran no assertion, and reports a skipped test as a failure unless it
    carries a written reason.

<Add project-specific rules below: boundaries, licensing, performance limits.>
