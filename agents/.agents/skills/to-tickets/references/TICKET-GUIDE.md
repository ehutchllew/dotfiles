# Writing tickets

This guide covers ticket content and relationships.

## Kinds

- `implementation` is code work.
- `acceptance` is the final review of the whole feature.
- `manual` is work only the user can do, such as a manual QA pass, a third-party dashboard, or a product decision.

## Relationships

- List the stories a ticket contributes to. A ticket doesn't have to complete a story alone. Prefactor and refactor tickets cover no stories.
- A blocker must be done before the ticket can start.
- An acceptance ticket covers every story that isn't withdrawn, is blocked by every implementation and manual ticket that isn't cancelled, and checks the spec's current revision.

## Sections

- What to build:
  - Implementation: the behavior this ticket makes work, from the user's point of view.
  - Acceptance: "Review the complete feature against the spec."
  - Manual: the action the user takes.
- Acceptance criteria: each criterion can be checked on its own. Each is one line. Include agreed examples that apply to the ticket.
- Verification:
  - Implementation: every-ticket gates from the spec's Testing decisions, plus applicable feature checks narrowed to the relevant existing package or directory when supported. Name the module or integration check the spec assigns to cover the change, if any. Refer to the spec for detailed test scenarios.
  - Acceptance: every command from the spec's Testing decisions in full, plus any manual evidence to check.
  - Manual: the steps the user follows and the evidence to record.
- Out of scope: nearby work this ticket must not touch, usually work that belongs to another ticket.
- Code references (optional): existing file or directory paths, symbols, and prior-art tests with a one-line reason each. These are starting points for navigation, not requirements.

## Rules

- Put existing file or directory paths, symbols, and prior-art tests in `Code references`, never in `Acceptance criteria`. Treat paths as starting points, not a fixed list of files to edit, and don't prescribe paths for brand-new files unless the location is a settled decision.
- Don't include implementation code. Concise schemas, state machines, or type and interface shapes are fine when prose would be less precise. Copy or reference the spec's contract rather than inventing a new one, and label any non-binding example as illustrative. Write each command as an exact terminal command, not prose. These rules don't apply to comments.
- Done and cancelled tickets can't be edited. Changes to finished work go in a new ticket.

## Example

The spec is at revision 1 with one story. `US 1` asks for item counts in the order summary. Its Testing decisions assign the count tests to the order summary module, list `npm run typecheck` as an every-ticket gate, list `npm test` as a feature check, and call for a manual check on a phone. All three tickets cover `US 1`.

| Kind | What to build | Acceptance criteria | Verification | Code references | Blockers |
| --- | --- | --- | --- | --- | --- |
| implementation | Show the total item quantity in the order summary. | An empty order shows zero. The count equals the sum of item quantities. | Cover the count in the order summary module's tests. Run `npm run typecheck` and `npm test -- src/orders/summary.test.ts`. | `src/orders/summary.ts` (`OrderSummary`): renders the summary. `src/orders/summary.test.ts`: prior-art summary tests. | None. |
| manual | Check item counts on a phone. | The count is readable without zooming. | Record the device and a screenshot in a comment. | None. | The implementation ticket. |
| acceptance | Review the complete feature against the spec. | Every story works. Feature verification passes. | Run `npm run typecheck`, `npm test`, and check the manual evidence. | None. | Both other tickets. |

Order totals are outside the implementation ticket. Desktop layout is outside the manual ticket. The acceptance ticket excludes repairs and spec changes.
