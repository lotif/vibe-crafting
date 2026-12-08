# `/vibe-crafting cr` — Code Review

Structured, spec-aware code review. Aliases: `/vibe-crafting cr`, `/vibe-crafting code_review`.

## Key Principle

The CR agent never has the coding agent's context. Decisions must be captured in code and specs, not in context windows.

If something important is only in conversation history, that's a bug in the process.

## Determine Scope

- **No specific scope provided**: Review `git diff HEAD` (both unstaged + staged changes)
- **Given scope**: Review the requested scope (e.g., "review file X", "review phase 3", "review src/main.rs", "review HEAD vs HASH", etc)

## Execution

Always run as a sub-agent — spawned fresh, no prior context from coding.

→ Read [references/spawning_subagents.md](references/spawning_subagents.md) for how to spawn sub-agents.

Pass the prompt from [references/cr_agent_prompt.md](references/cr_agent_prompt.md), plus scope description.

### Example invocation

> Spawn a code review sub-agent with the following task:
>
> "Review the git diff using the spec-driven development code review guidelines. The project is at [path]. Read the functional spec and architecture to verify implementation matches design."

## Re-Review

If the user provides prior CR feedback (or this is called from a loop), pass it as `<prior_cr_feedback>` to the CR sub-agent:

```
<prior_cr_feedback>
[Prior CR content here]
</prior_cr_feedback>
```

The CR prompt handles verification of prior issues.

## Post-Review

Present findings to the user:

> Code review complete:
>
> ### Critical (must fix)
> - [file:line] [description]
>
> ### Moderate (should fix)
> - [file:line] [description]
>
> ### Mild (consider fixing)
> - [file:line] [description]
>
> ### Quick-fix candidates
> - [file:line] (Severity) [description — the reviewer's exact change]
>
> [Or: No issues found — implementation looks good!]

If issues exist and user wants fixes:

- User can fix themselves, then re-run `/vibe-crafting cr` with prior feedback
- Or coding agent can address them, then re-run CR with prior feedback

Re-run `/vibe-crafting cr` with prior feedback after fixes. What to act on is the user's call, not the reviewer's. If the user asks to apply the quick-fix candidates, spawn a quick-fix sub-agent with the instructions in [references/quick_fix_prompt.md](references/quick_fix_prompt.md) and the candidates verbatim.

## Posting to GitHub

When you submit this review on GitHub, the review body and every inline comment start with the attribution note. Kind is `Code review` on the review body and `Comment` on each inline comment. Command is `/vibe-crafting cr`. The findings you present in chat stay in the format above — add the note at publish time, not in the CR sub-agent's return.

→ Read [references/shared/github_attribution.md](shared/github_attribution.md).

## References

- [references/spawning_subagents.md](references/spawning_subagents.md) — How to spawn sub-agents
- [references/cr_agent_prompt.md](references/cr_agent_prompt.md) — Prompt passed to CR sub-agent
- [references/quick_fix_prompt.md](references/quick_fix_prompt.md) — Prompt passed to quick-fix sub-agents
- [references/shared/github_attribution.md](references/shared/github_attribution.md) — Note required at the top of a GitHub review, its comments, and a PR description
