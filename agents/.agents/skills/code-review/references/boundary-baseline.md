# Boundary baseline

Each behavior has one feature module that owns it: a cohesive module that encapsulates the behavior and changes. Feature modules have focused responsibilities and compose other modules through their public interfaces. Like the smell baseline, the repo's rules override this, and each match is a judgement call. Feature Envy, Divergent Change, Shotgun Surgery, and Middle Man in the [smell baseline](smell-baseline.md) cover the code side.

## Code

- Repeated decision: if a caller re-decides, or re-declares, something an owning module already decides, then it should call the owner instead.
- Blurred Responsibility: if a caller defines a rule or behavior that belongs in an owning module, then the definition should be moved to the owner and referenced by the caller instead.
- Reached-in state: if a module reads or changes another module's internal state, then it needs to go through that module's public interface.

## Tests

Module tests check the behavior the module owns through its public interface. Use integration tests to check how modules work together without repeating each module's test cases.

- Wrong owner: if a module test re-checks cases another module owns, then keep those cases in the owner's tests and check only the caller's behavior here.
- Repeated case: if more than one file, or test case, tests the same behavior without any differences, then keep only one.
- Internals: if the test asserts on a collaborator's internal state or a private helper, then refocus on the module's output instead.
- Test data: if a test calls the code it’s testing to get an input or an expected result, then use a value or a fixture instead.
- Test helpers: if a helper sets a value that matters to the test, then pass that value to the helper from the test.
- Untabled variants: if tests run the same steps with different inputs, including parallel features behind one guard, then create a table driven test.
- Unreachable case: if the case can't affect the code path, such as a field the code never reads, then drop the test.
- Vacuous assertion: if the assertion can't fail when the behavior regresses, then drop the assertion.
- Walkthrough: if one test steps through more states than the code distinguishes, then keep the distinct transitions instead.
- Unrequested case: if a test covers either an extreme niche case or a rare case that neither the spec nor a known bug requires, then flag it as a smell. If the spec requires the case, say so in the finding.
