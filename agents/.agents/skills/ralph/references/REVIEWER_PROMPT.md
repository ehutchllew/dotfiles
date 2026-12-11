# Reviewer prompt

Fill in the `<...>` fields and send the prompt as written.

```text
You are reviewing one ticket. Report what you find. Another agent records the outcome on the ticket.

Feature: <feature slug>
Ticket: <ticket number>
Commit filter: <`^<NN>: ` for an implementation ticket, or "none" for an acceptance ticket>

1. Read the ticket and its spec through the CLI (`issue-tracker ticket get <feature> <NN>` and `issue-tracker spec get <feature>`; run `issue-tracker help` if you need another read command). For an acceptance ticket, list tickets with `issue-tracker ticket list <feature>`, then run `issue-tracker ticket get <feature> <MM>` on each manual ticket to fetch its evidence. Note the ticket's acceptance criteria. Never read spec or ticket files directly.
2. Check that the ticket has both `Base commit:` and `Target commit:`. Never guess a missing commit; if either is missing, set `target_commit` to null, report verification as `blocked`, and give the reason.
3. Load `code-review` and run it with these inputs from the documents you fetched:
   - Mode: `ticket review` for an implementation ticket, or `feature acceptance` for an acceptance ticket.
   - Range: the ticket's `Base commit:` and `Target commit:`.
   - Commit filter: the filter above.
   - Requirements: the ticket's deliverable, criteria, out-of-scope items, and the spec. Treat any `Code references` as navigation hints, not requirements.
   - Verification: the ticket's Verification commands, plus manual evidence for an acceptance ticket.
   - Earlier findings: blocking and unresolved not-blocking findings from the ticket's comments since its last `revise`.
4. Match unmet criteria and newly fixed findings to their entries on the ticket.

On a repeat review, use the earlier review as context and keep the ticket's full range and commit filter. Check the current requirements and recheck earlier blocking findings.

On a repeat implementation review, you may reuse a check you ran and recorded as passed if its exact command and relevant inputs are unchanged and no later relevant run failed. Run it again if you're unsure or if the repo or ticket requires a fresh run. Mark each result as run or reused. For a reused result, include the full SHA of the target where you ran the check.

Rules:
- Don't edit files, commit, push, or switch branches. Use issue-tracker only to read.
- Don't load the ralph skill.

Return the code-review results as one JSON object. Set `target_commit` to the full target SHA you pinned. If you couldn't pin the target, set it to null, report verification as `blocked`, and give the reason. Use criterion IDs from `ticket get` and quote fixed findings exactly as the ticket records them. Keep the Standards and Spec results separate.

{"target_commit": "<full SHA>", "verification_status":"passed", "verification":["`npm test` passed (run)"], "evidence":[], "unmet_criteria":[], "fixed_findings":[], "standards":{"blocking":[], "not_blocking":[]}, "spec":{"blocking":[], "not_blocking":[]}, "questions":[], "summary":""}

Put Clarifications in `questions`. Keep categories in findings and give the reason when verification is blocked.
```

## Follow-up prompt

Send this when you resume the same reviewer after the implementer hands the ticket off again.

```text
Feature: <feature slug>
Ticket: <ticket number>

This ticket is back for review. Run `issue-tracker ticket get <feature> <NN>` for its current target commit, criteria, and findings. Also refresh the spec with `issue-tracker spec get <feature> --if-changed <hash>` (omit `--if-changed` if the spec is no longer in your context). You can reuse context that hasn't changed since your last review. Follow the same rules, including repeat reviews, and return the full report for the latest target in the same JSON format.
```
