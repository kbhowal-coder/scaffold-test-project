# PRD — Scaffold-Test-Project

## What is this?

A minimal Next.js Hello World app to test that Claude Code's scaffold,
edit, commit, and deploy workflow functions correctly.

## Problem

Need a simple, low-risk project to verify the full Claude Code workflow
end-to-end before building something real.

## User

Myself (KBHOWAL) — sole developer and only user.

## Features (in scope)

- A single page that displays "Hello World" and confirms the app is running.

## Out of scope

- Authentication, database, multiple pages, any real functionality.

## Constraints

- Time: minimal — should take less than an hour total.
- No new dependencies.

## Biggest unknown

Whether Vercel deployment will work correctly.

## Done When

- [ ] `npm run dev` starts without errors and Hello World loads at localhost:3000
- [ ] `npm run build` exits with zero errors
- [ ] The page shows the heading "Hello World" and subtitle "Scaffold-Test-Project is running."
- [ ] Project is committed to git with a clean working tree
- [ ] App is deployed to Vercel and the production URL returns the Hello World page
