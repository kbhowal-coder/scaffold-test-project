# Plan — Scaffold-Test-Project

## Goal

Verify Claude Code's full workflow (scaffold → edit → commit → deploy)
using a minimal Next.js Hello World app.

## Approach

1. Scaffold is already complete — app/page.tsx shows Hello World.
2. Commit all scaffold changes (done).
3. Deploy to Vercel and confirm the production URL works.

## Files

- `app/page.tsx` — Hello World homepage (done)
- `app/layout.tsx` — Root layout (done, untouched)
- `CLAUDE.md` — Project rules (done)
- `README.md` — Setup instructions (done)

## Dependencies

None. All installed via create-next-app.

## Risks

- Vercel deployment may fail if the project isn't linked to a Vercel account.
  Mitigation: use `vercel deploy` via CLI and check logs on failure.

## Definition of Done

See PRD.md — Done When section.
