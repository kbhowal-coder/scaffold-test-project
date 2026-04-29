## Project: Scaffold-Test-Project

A minimal Next.js test project to verify Claude Code scaffolding and workflow.

## Tech Stack

- Frontend: Next.js 16 (App Router)
- Styling: Tailwind CSS
- Language: TypeScript
- Deployment: Vercel

## Key Commands

- Dev server: `npm run dev` (port 3000)
- Build: `npm run build`
- Lint: `npm run lint`

## File Structure

- `app/` — App Router pages and layouts
- `public/` — Static assets

## Rules

- Keep changes minimal — this is a test project
- No extra dependencies without approval

---

## Autonomous Build Rules

### How to pick up a task

1. Read `PRD.md` for the goal and Done When checklist.
2. Read `spec/plan.md` for the current approach and file list.
3. Read `PROGRESS.md` and find the first item marked `[ ] In progress` or `[ ] Next`.
4. Move that item to `[ ] In progress` in PROGRESS.md before touching any code.

### Checks to run before committing

Run all three — fix failures before committing, never skip:

1. `npm run typecheck` — zero TypeScript errors
2. `npm run lint` — zero ESLint errors
3. `npm run format:check` — code is formatted (run `npm run format` to fix)

The pre-commit hook enforces this automatically.

### What counts as "done"

A task is done when:

- [ ] The behaviour described in the task matches the code
- [ ] All three checks above pass
- [ ] The item is marked `[x] Done` in PROGRESS.md
- [ ] Changes are committed via `/commit`

Do not mark done until all four hold.

### When to stop and ask

Stop and wait for user input if:

- A required dependency is not installed
- A file needs to be deleted or renamed
- The task conflicts with something already in the codebase
- The correct behaviour is ambiguous from the plan
- Any check fails and the fix isn't obvious in one step
