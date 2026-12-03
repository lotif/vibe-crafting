# `/vibe-crafting continue` — Resume Work

Resume work on the active project. The "what should I do next?" command.

## Process

### 1. Read State

Load `.specs_skill_state/current_project.md` to find active work. Two formats:

```
Current Project: /specs/projects/PROJECT_NAME
Branch: project-branch
Base: main
```

`Branch` and `Base` are present for projects started after the branch requirement. Older state files may only have the `Current Project` line.

```
Current Task: tasks/[slug]
```

If a task is active, skip to step 3's task branch.

### On the project branch

Skip this when the active work is a task, or when there is no active project.

When the state file has a `Branch` line, later work on that project happens on that branch. Do not ask which base again, and do not open a second branch.

- If `git branch --show-current` already matches `Branch`, continue.
- If it doesn't, and `git status --porcelain` is empty, check out `Branch` before doing anything else.
- If the working tree is dirty, stop and show the user what's uncommitted. Do not stash, discard, or commit unless they explicitly tell you to.
- If there is no `Branch` line, the project predates this requirement. Stay on the current branch unless the user asks for a new one.

### 2. No Active Project

If no active project (file doesn't exist or is empty):

List available project directories under `/specs/projects/`:

> No active project found. Available projects:
> - [project1]
> - [project2]
> - [...]
>
> Which project would you like to work on?

Set the selected project as active and proceed to step 3.

### 3. Determine Current State

**If active work is a task** (`Current Task:` format):
- Read the task file from `.specs_skill_state/tasks/[slug].md`
- If `status: active`: offer to resume implementation (re-enter the implement flow via `/vibe-crafting task` mechanics)
- If `status: complete`: report done, suggest next action

Task resume enters the implementation flow directly — no clarification re-run.

**If active work is a project** (`Current Project:` format):

Check the frontmatter `status` on each artifact in dependency order:

```
project_overview.md → functional_spec.md → ui_design.md (if exists)
→ architecture.md → components/ (if exists) → implementation_plan.md
```

- **If any spec artifact is missing or `status: draft`**: Resume the `new_project` flow at the next incomplete step
- **If all specs are `complete`**: Implementation time

### 4. Routing Logic

**If in speccing phase (artifacts incomplete):**

> Project [PROJECT_NAME] — continuing with [next step name]:
>
> - [artifact_name.md] is [draft/missing]
> - [next steps]
>
> Proceeding with [step name]...

Load the corresponding step reference file (step_functional_spec.md, step_architecture.md, etc.) and proceed with that step.

**If all specs complete but phases remain:**

> Project [PROJECT_NAME] — all specs complete. Ready to implement:
>
> - [ ] Phase 1: [description]
> - [ ] Phase 2: [description]
> - [ ]
>
> Implement next phase only, or all remaining phases?

This routes to `/vibe-crafting implement` behavior.

**If all phases complete:**

> Project [PROJECT_NAME] — all phases implemented!
>
> What would you like to do?
> - Start a new project: `/vibe-crafting new_project`
> - Review code: `/vibe-crafting cr`
> - Something else

### 5. Confirm

Always confirm before taking action:

> About to: [action description]
>
> Proceed?

Wait for user confirmation before executing.

## Notes

- This command is a router — it doesn't do the work itself, it determines what to do next and loads the appropriate reference
- State is read from artifact frontmatter, not from a separate tracking file
- If user manually edited files and states are inconsistent, surface that and ask how to resolve
