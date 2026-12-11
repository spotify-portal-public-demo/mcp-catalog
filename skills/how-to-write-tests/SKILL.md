---
name: write-tests
description: Writes focused unit and integration tests matching the repository's existing test framework and conventions. Use when asked to add test coverage, write regression tests for a bug fix, or test a new module or endpoint.
argument-hint: "[file-or-symbol]"
---

# Write Tests

Write targeted, maintainable tests for the requested file, function, or behavior.

## Workflow

1. **Inspect the target code.** Read the implementation and its callers to identify public contracts, state transitions, error paths, and edge cases.
2. **Match existing conventions.** Find an existing test file next to the target (or in the nearest test directory) and mirror its runner, assertion library, mocking style, fixtures, and file naming. Do not introduce a new test library.
3. **Check current coverage.** Read any existing test file for the target first. Extend existing `describe` blocks rather than creating duplicate files or overlapping cases.
4. **Design the test list.** Aim for one test per distinct behavior or edge case:
   - Happy path for each public behavior
   - Boundary and empty/null/invalid inputs
   - Error handling and failure recovery paths
   - Regression case (when fixing a bug, reproduce the failure first if feasible)
5. **Write clean tests.**
   - Assert observable behavior and return values, not private implementation details.
   - Mock only at system boundaries (network, clock, filesystem, external services).
   - Keep each test isolated: clean up timers, mocks, and temp state in `afterEach`.
   - Use fake timers instead of real `sleep`/`setTimeout` waits.
   - Avoid brittle snapshots of large structures when focused assertions work.
6. **Verify.** Run the targeted test file first, then any relevant lint/typecheck command. Confirm the tests fail if the tested behavior is broken, and pass cleanly as committed.

## Avoid

- Multiple tests exercising the exact same branch with trivially different inputs.
- Re-testing framework behavior or trivial getters/setters.
- Leaving skipped tests (`.skip`), debug logs, or uncleaned temp files behind.
- Weakening assertions or adding `as any` casts just to make a test compile.

## Report

When finished, summarize:
- Test files added or updated
- Key behaviors and edge cases covered
- Exact test command run and its result
