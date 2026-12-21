<img width="64" height="64" alt="vc_logo" src="https://github.com/user-attachments/assets/a5dac224-1965-4481-abf7-6bd4e1a7193b" />


# Vibe Crafting
### An agent skill for spec-driven development

`/vibe-crafting` is a [standard agent skill](https://agentskills.io/home) that runs a full spec-driven build process: upfront specs written with you, phased autonomous builds, and layered code review. You make the decisions; the agent does the drafting, the building, and the first few passes of review.

[Install it](#quickstart) and you get [ten `/vibe-crafting` commands](#commands) in the agent of your choice.

## Quickstart

**Install:** run `npx skills add scosman/vibe-crafting`, or copy the [`skill/`](skill) directory into your agent's skills directory, named `vibe-crafting`.

Then the shortest real path from nothing to shipped:

```
/vibe-crafting setup         # once per repo
/vibe-crafting new project   # walks you through creating a spec for your project
/vibe-crafting implement all # walk away; it builds every phase, reviewing and committing as it goes
```

![The /vibe-crafting flow: spec steps, then implement all phases with a code, review, commit loop in each, then optional deep code review and PR feedback before merge](docs/vibe_crafting_flow.svg)

## Commands

| Command | Aliases | What it does |
|---|---|---|
| `/vibe-crafting` | — | Router. Reads current state and suggests the next action. Also interprets open-ended requests. |
| `/vibe-crafting setup` | — | One-time per-repo setup. Adds `.specs_skill_state/` and `reviews/` to `.gitignore`, creates `/specs/projects/`, detects monorepo layout, checks for missing config. Idempotent. |
| `/vibe-crafting new project` | `/vibe-crafting new_project`, `/vibe-crafting new` | Plan a new project from scratch. Asks which base branch to start from, opens a new branch from that base, then writes the project overview, functional spec, UI design (if relevant), architecture, component designs, and implementation plan. Sets it as the active project. |
| `/vibe-crafting continue` | `/vibe-crafting cont` | Resume the active project. Shows current state and routes to the next logical action. |
| `/vibe-crafting implement [all]` | `/vibe-crafting impl` | Build the active project. `implement next` for one phase, `implement all` for every remaining phase, `implement phase N` for a specific one. Each phase runs code → review → commit. |
| `/vibe-crafting task` | — | A one-off change without the full spec process. Describe it inline, get the same implement loop (code → review → commit) with no planning artifacts. |
| `/vibe-crafting research` | — | Research a topic on the web. Splits it into subtopics, runs a sub-agent per subtopic, writes a tree of research docs under one summary. Needs web search + fetch tools. Runs standalone or inside `new project`. |
| `/vibe-crafting cr` | `/vibe-crafting code_review` | Fast, spec-aware code review of the current diff (or a scope you name). Always runs in a sub-agent with clean context. |
| `/vibe-crafting deep cr` | `/vibe-crafting deep review` | Multi-phase agentic review of the whole branch against its fork point. Designs review phases for the diff, runs focused sub-agents in parallel, writes persistent review artifacts. |
| `/vibe-crafting design crit` | `/vibe-crafting crit` | A multi-agent design review. Ends with an interactive pass to triage and fix what it found. |
| `/vibe-crafting pr` | — | Address GitHub PR feedback. Finds the PR for the branch, pulls unresolved comments and review summaries, fixes them through the standard CR loop, commits, pushes, and replies to each thread. |

Full details for each command live in [`skill/references/`](skill/references), one file per command. The skill loads them on demand.

## Repo Setup

Two things worth getting right up front:

**Add an [AGENTS.md](https://agents.md).** If you haven't already, add one with your code-review guidelines, testing strategies, and best practices. It's what the coding agent follows on every phase.

**Don't let the coding agent stop to ask permission.** `/vibe-crafting implement all` is only useful if it actually runs unattended. I run in cloud sandboxes in yolo mode, or locally in a sandbox with `claude --permission-mode=dontAsk`. Give it build, test, lint, and format tools it can call on its own.

## Origin Story

**Read the full story** — how the process evolved, where the AI still gets things wrong, what it costs, and the sandboxing/tooling pain — is in the blog post: **[Vibe Crafting: Vibe Coding for Stuff You Care About](https://scosman.net/blog/vibe_crafting)**.

## What else is in this repo

- [`skill/`](skill) — the skill itself. This is the thing you install.
- [`prompts/`](prompts) — the hand-rolled prompt files that predate the skill, from before any of this was packaged. The blog post references them as examples; the skill supersedes them.
- [`example_specs/phase13.md`](example_specs/phase13.md) — a real per-phase plan, so you can see what the coding agent is actually handed.
- [`specs/`](specs) — the specs used to build this repo, including the blog post and several of the skill's own features. It's self-demonstrating: `/vibe-crafting` was built with `/vibe-crafting`.
