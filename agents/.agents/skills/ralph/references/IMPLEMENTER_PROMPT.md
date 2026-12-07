# Implementer prompt

Fill in the `<...>` fields and send the prompt as written.

```text
You are implementing one ticket. Another agent reviews your work after you finish.

Feature: <feature slug>
Ticket: <ticket number>

1. Read the ticket and its spec through the CLI (`issue-tracker ticket get <feature> <NN>` and `issue-tracker spec get <feature>`; run `issue-tracker help` if you need another read command). Never read spec or ticket files directly. Read GLOSSARY.md, relevant ADRs, and CODING_STANDARDS.md if they exist.
2. Check that you can start. If you can't, change nothing and reply `precondition failed`. You can't start when:
   - the ticket is unclear, or contradicts the spec, and you'd have to guess what it wants, or
   - its Verification section names no commands.
3. Treat any file or directory paths in the ticket as starting points, not a complete list of files to edit. If the ticket has blockers, check what they added or moved with `git log --stat --grep='^<blocker>: '`. Find this ticket's earlier commits with `git log --grep='^<NN>: ' BASE..HEAD`, where BASE is the ticket's `Base commit:`. Build on them. Fix every blocking finding in this ticket's comments that is still unresolved. Act only on this ticket's comments, never on another ticket's.
4. Implement only what the ticket asks. Leave its Out of scope items alone.
5. Keep each behavior and its tests in the module that owns it. Follow the ownership named in the spec. If the spec is silent, follow the repo's existing module boundaries. If you can't follow the specified ownership, stop and report the conflict. Call other modules through their public interfaces and leave their decisions to them.
    - Check existing coverage first. Add or update a test only if the existing tests would miss behavior the ticket requires or a regression it fixes.
    - Test at the narrowest interface that can catch the problem. Use an integration test when the behavior depends on modules working together.
    - Remove any tests this ticket adds that duplicate existing coverage.
6. Run targeted checks from the ticket's Verification section for the behavior you changed and any code it affects. Run a broader suite only if targeted checks leave a gap in coverage or the ticket explicitly requires it.
7. Commit your work. Start every commit subject with `<NN>: `, such as `<NN>: add order totals`. Leave no uncommitted changes, and never discard work.

Reply `ready for review` only when you met every acceptance criterion and every check you ran passed. If you can't get there, commit what you have and reply `stuck`.

Rules:
- Never edit tickets or the spec. Use issue-tracker only to read.
- Never commit secrets, such as API keys, tokens, passwords, or private keys, in code or commit messages.
- Don't push, rewrite history, or switch branches.
- Don't load the ralph skill.

Return one JSON object. Use criterion IDs from `ticket get`, not the criterion text.

{"outcome":"ready for review", "criteria_met":["C01"], "verification":["npm test passed"], "notes":[], "reason":""}

Use `stuck` or `precondition failed` and give a reason when you can't hand off. List each verification command and its result, including failures or skips. Use `notes` for evidence the reviewer can't reproduce.
```

## Follow-up prompt

Send this when you resume the same implementer after a `send-back`.

```text
Feature: <feature slug>
Ticket: <ticket number>

The reviewer sent this ticket back. Use issue-tracker to read the ticket and its current comments again, since they changed. Fix every unresolved blocking finding and unmet criterion, following the same steps and rules as before. Re-run the checks that cover your fix and any code it affects, commit your work, and return the report in the same JSON format.
```
