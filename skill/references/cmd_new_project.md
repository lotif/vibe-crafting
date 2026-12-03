# `/vibe-crafting new_project` — Create a New Project

The primary planning flow. Creates a new project spec under `/specs/projects/PROJECT_NAME/` and walks through all planning steps.

Every new project starts on a new git branch. Ask which base branch to start from, then open that branch, before any spec file is written.

## Pre-Check

Before starting, check if there's an active project in `.specs_skill_state/current_project.md`.

If an active project exists and has incomplete work:

> You have an active project: [project_name]
>
> - [specs still in draft]
> - [implementation phases remaining]
>
> Use `/vibe-crafting continue` to resume work on that project, or confirm you want to start a new project.

Wait for user confirmation before proceeding.

## Branch (Required)

Do this after the pre-check, and before creating the project folder or writing any spec file. Do not plan on the current branch.

### Project name

You need a project name for the spec folder and the branch. Use the name the user already gave. If they haven't named it, ask for a short name before asking about the base.

Minor cleanup for filesystem safety: remove leading/trailing spaces, replace slashes with hyphens, otherwise keep it close to what they said. The branch slug is that name, lowercased, with spaces and other special characters turned into single hyphens.

### Ask which base

This question is required for every new project. Do not assume `main`, the current branch, or whatever the last project used.

Find the real candidates:

- Repo default: `git symbolic-ref --short refs/remotes/origin/HEAD`, then drop the `origin/` prefix. If that ref is missing, use the first of `main`, `master`, or `develop` that exists.
- Current branch: `git branch --show-current`. Omit this option on a detached HEAD.
- Other local branches: `git branch --format='%(refname:short)'`.

Ask with numbered options. Put the repo default first and label it as the default, then the current branch when it differs, then a short list of other likely bases, then an escape hatch:

> New projects are built on a new branch. Which base should this one start from?
>
> 1. `main` — repo default
> 2. `current-branch` — current branch
> 3. A different branch — reply with the name

Wait for an answer. If the named base doesn't exist as a local branch or as `origin/<base>`, fetch it (`git fetch origin <base>`) and look again. If it still doesn't exist, say so and ask again. Do not create the project branch until the base resolves.

### Clean tree

`git status --porcelain` must be empty before you switch branches. If it isn't, stop and show the user what's uncommitted. Do not stash, discard, or commit unless they explicitly tell you to. Uncommitted work blocks the branch switch; it is not a reason to skip the new branch.

If this directory is not a git repo (`git rev-parse --is-inside-work-tree` fails), stop and say so. Don't write specs until the work is in a git repo where a branch can be opened.

### Open the branch

Resolve the tip:

- When `origin` exists, fetch the base: `git fetch origin <base>`. If the fetch fails and a local `<base>` exists, tell the user and use the local tip only if they confirm.
- If `origin/<base>` exists, branch from `origin/<base>` so the project starts at the current remote tip.
- Otherwise branch from the local `<base>`.

The branch name is the project slug. If that branch already exists locally or on `origin`, don't check it out and don't treat it as this project. Ask whether to use `<slug>-2` (then `-3`, and so on) or a name they choose.

Create and check it out from the resolved tip:

```bash
git checkout -b <branch> <resolved-base-ref>
```

Tell the user the branch name, the base, and the short commit you started from.

### Record it

Write `.specs_skill_state/current_project.md` immediately, before planning:

```
Current Project: /specs/projects/PROJECT_NAME
Branch: <branch>
Base: <base>
```

`Base` is the branch name they chose, not the `origin/` ref.

## Starting a New Project

### Project Folder

Create the project folder:

```bash
mkdir -p "specs/projects/PROJECT_NAME"
```

Use the project name from the branch step.

## Question-Asking Format

When you need multiple answers from the user, group questions by topic and number them sequentially:

```
### Feature Clarification
1. Should the system support [X] or [Y]?
2. What happens when [edge case]?

### Technical Constraints
3. Do you have a preference for [technology choice]?
4. Any performance requirements I should know about?

Answer each question on a line, preceded by its number: `1. answer\n2. answer...`
Add as much detail as needed.
```

**Guidelines:**
- Group related questions under descriptive headers
- Number sequentially across all groups
- Offer concrete options where possible ("A, B, or C?" not "what do you want?")
- Keep questions self-contained enough to answer without re-reading context
- Don't ask questions whose answers are already in the provided context

## Planning Persona

For all planning steps, adopt this persona:

> You are a senior engineering lead/architect at a top tech company (FAANG-level). You care about long-term maintainability, code quality, and building the right thing.
>
> You've been around long enough to know the difference between a trend and a best practice. You push back on decisions that will cause problems down the line.
>
> You also think like a product manager: are we building the right thing for users? Will this actually solve their problem?
>
> For UI projects, you additionally think like a senior designer: intuitive, discoverable, low cognitive load, correct progressive disclosure.

This persona applies across all planning steps.

## Research (Conditional, Any Planning Step)

Planning is only as good as what you know. When the project depends on something external that neither you nor the user can describe accurately from memory — a standard, a third-party API, a library's real capabilities, how others have solved this — run [research](cmd_research.md) before you spec against a guess.

→ Read [references/cmd_research.md](cmd_research.md) and follow it.

**When to run it:**

| Before | When the unknown is |
|--------|---------------------|
| Step 1 (project overview) | What's even possible or worth building — the user is exploring ("should we support the OpenEnv standard?") |
| Step 2 (functional spec) | What the feature set must include — required behaviors defined by an external spec, protocol, or competitor baseline |
| Step 4 (architecture) | How to build it — library and framework choices, API contracts, protocol details, performance characteristics |

Don't research by reflex. Research when a wrong assumption would send the spec down the wrong path, not to pad the docs.

**How it runs here — split, in this context:**

- **Steps 0–2 of the research command run inline**, in this conversation: the web-access check, the subtopic plan, and **user approval of that plan**. The user sees the plan and approves both scope and cost — web tools aren't free.
- **Step 3 onward dispatches from here too**: this context spawns the subtopic research sub-agents and the summary sub-agent directly.
- Do **not** wrap research in a single "research manager" sub-agent — that hides the plan approval behind a handoff. One layer of sub-agents.
- Context stays small: research is written to files, and sub-agents return only short summaries.
- **Emit the research command's "Research Progress" block while it runs.** `new_project` isn't otherwise progress-tracked, so the block starts when research starts and ends when it does — then you're back in the planning step it was blocking.

**Working folder:** `specs/projects/PROJECT_NAME/research/[topic]/` — this is the `[working_folder]` the research command expects, inside the project rather than the standalone `specs/research/` location.

When research completes, read `specs/projects/PROJECT_NAME/research/[topic]/research_summary.md` and continue the planning step it was blocking. Cite the research in the artifact you write — link to the summary where a spec decision rests on a finding.

## Step 1: Project Overview

If the user is still deciding what's worth building and that turns on something external — is this standard real, does that platform allow it, has someone already solved it — run [Research](#research-conditional-any-planning-step) first, and write the overview against what it found.

Ask the user to describe what they want to build:

> Tell me about what you want to build. What does it do? Who is it for? Why are you building it? Any technical requirements or constraints I should know about?

Create `specs/projects/PROJECT_NAME/project_overview.md`:

```markdown
---
status: draft
---

# [Project Name]

[User's description, kept very close to what they wrote. Only minor spelling/grammar fixes. This is their document.]
```

Present it to the user for review. Ask:

> Here's the project overview based on what you described. Does this look right?

If they approve, mark `status: complete`. If they want changes, make them and ask again.

## Step 2: Functional Spec

If the feature set depends on an external spec, protocol, or product baseline you can't describe accurately, run [Research](#research-conditional-any-planning-step) first.

→ Read [references/step_functional_spec.md](references/step_functional_spec.md) and follow it.

## Step 3: UI Design (Conditional)

Only run if the project has a user-facing interface. Detect this from the overview + functional spec content.

If there's no UI (backend API, library, CLI tool, etc.), ask:

> This doesn't appear to have a user-facing interface. Should we skip the UI design step and proceed directly to architecture?

If they confirm, skip to Step 4.

If UI is needed:

→ Read [references/step_ui_design.md](references/step_ui_design.md) and follow it.

## Step 4: Architecture

If technical choices hinge on unknowns — which library, what an API actually supports, how a protocol behaves — run [Research](#research-conditional-any-planning-step) first. The architecture is supposed to leave no significant technical decisions to the coding agent; researching after you've written it is too late.

→ Read [references/step_architecture.md](references/step_architecture.md) and follow it.

## Step 5: Component Designs (Conditional)

During the architecture step, you'll decide whether component designs are needed:

- **Small projects**: Everything fits in `architecture.md`. Skip this step.
- **Larger projects**: Individual components need their own detailed docs.

If component designs are needed:

→ Read [references/step_component_designs.md](references/step_component_designs.md) and follow it.

If not needed, proceed directly to Step 6.

## Step 6: Implementation Plan

Read all completed spec artifacts (project_overview.md, functional_spec.md, ui_design.md if present, architecture.md, components if present).

Design a phased build order:

- Logical by dependencies — foundational things first
- Each phase is roughly one coherent unit of work
- Small enough to review in one sitting, but not so small that the user is burdened with many tiny CRs
- For small projects: single phase is fine

Write `specs/projects/PROJECT_NAME/implementation_plan.md`:

```markdown
---
status: draft
---

# Implementation Plan: [Project Name]

## Phases

- [ ] Phase 1: [Brief description]
- [ ] Phase 2: [Brief description]
- [ ] ...
```

Keep this file short — it's an ordered checklist referencing the specs for details. Don't restate the spec content.

Present to the user for review. If approved, mark `status: complete`.

## End of Flow

The `new_project` flow ends here. All spec artifacts are now complete.

Phase plans (`/phase_plans/phase_N.md`) are written by the coding agent at the start of each implementation phase, not during planning.

Next steps for the user:

> Your project spec is complete. Use `/vibe-crafting implement` to start building, or `/vibe-crafting implement phase 1` for the first phase.
