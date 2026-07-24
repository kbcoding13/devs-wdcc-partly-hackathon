# CLAUDE.md

> Context file for AI coding agents (Claude Code, etc.).
> Fill the blanks once tomorrow's idea lands — takes ~2 minutes.
> The point: an agent reads this first and is instantly productive instead of guessing.

## What this project is
<!-- One or two sentences. The pitch, not the tech. -->
_______ — _______.

Example: "TimeTree — see decisions as pathways and visualise their outcomes."

## Stack
<!-- Fill in tomorrow once chosen. Delete what you don't use. -->
- Language: _______
- Backend: _______
- Frontend: _______
- Database: _______
- Key APIs / services: _______ (e.g. sponsor APIs — Serato / Visa / gd1)

## Folder structure
- `backend/` — API server, stack TBD tomorrow
- `frontend/` — static page, will become the real UI
- `docs/` — pitch notes, architecture, decisions log
- `tests/` — tests (add when stack is chosen)

## Commands
<!-- The exact commands to run things. Keep these true and tested. -->
- Install deps: _______
- Run backend: _______  (serves on http://localhost:8000)
- Run frontend: _______
- Run tests: _______

## Conventions
<!-- How you want an agent to behave in this repo. -->
- Commit style: small and frequent — commit after every working change, not big dumps.
- Keep secrets in `.env` (never commit). Use `.env.example` for the shape.
- Don't touch: _______ (anything an agent should leave alone)

## Current focus
<!-- Update this as you go so an agent always knows the live task. -->
Right now we're building: _______

## Known limitations / scope cuts
<!-- What you deliberately faked or scoped down — also your pitch Q&A ammo. -->
- _______

## Decisions log
<!-- Every "we chose X because Y" goes here. Read this before pitch Q&A. -->
- _______ because _______