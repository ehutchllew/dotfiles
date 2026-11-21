---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Format a round like so:

```
**Q1** - **<question title>**: <question, plus context needed to answer it>

- **A. <short summary>**: <small example>. Ramification: <what it commits you to or rules out>
- **B. <short summary>**: <small example>. Ramification: <...>

Recommended: A, because <reason>

---

**Q2** - **<question title>**: <question>

Recommended: <answer>. Ruled out <obvious alternative>, because <reason>.
```

The user should be able to accept your recommendation with a short reply, like "yes" or "Q1: B".

Before recommending, list the answers a competent engineer might reasonably choose. Keep an option only if you can name a realistic situation where you would recommend it. Drop options that differ only in wording or that no one would pick. Two to four options is typical. If only one survives, don't invent others; use the single-answer format and name the obvious alternative you rejected and why, in one line.

Leave out a ramification when it would only restate the summary.

When a term like "valid" or "malformed" could lead to different behavior, ask about a representative boundary case. Settle what should pass, what should fail, and what the feature won't check.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. Don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the sub-agent to report; ask the rest of the frontier now. The _decisions_ are the user's.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Close it with the template in [SHARED-UNDERSTANDING.md](./references/SHARED-UNDERSTANDING.md). Do not act on it until the user confirms you have reached a shared understanding.
