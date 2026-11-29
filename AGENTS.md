# AGENTS.md

Rules for AI coding agents working in this repository.

## Who

- **Owner:** Derek Fairfield
- **Brand:** Two Valley Intelligence (a Fairfield Kr8tive LLC brand)
- Derek is a coding beginner. Write clean, simple, commented code.
- Update the README when behavior changes.
- Give plain-English setup steps and a launch checklist for anything that goes live.
- Put a plain-English summary at the top of every pull request.

## Brand

- In prose, use **Two Valley Intelligence** or **Two Valley** (two words).
- In domains, handles, code, and package names, use **TwoValley** (one word).
- Tagline: **Built Unlike Human**
- Never use **1Vibe** (retired).
- Public page footer format:

  ```text
  © [Year] [Brand] · A Fairfield Kr8tive LLC brand
  ```

- Use exact brand spellings. Never invent brand names.

## Hard stops

Do **not** do any of the following without Derek’s written approval:

- Spend money or sign up for paid plans
- Change DNS, domains, nameservers, or production settings
- Add, print, or commit credentials, API keys, tokens, or `.env` files
- Push to `main`
- Delete data, branches, or files you did not create

## How to work

- Make the smallest change that solves the task.
- Branch name format: `cursor/short-task-name`
- Run build and tests before opening a PR, and report the results in the PR.
- PR description must include:
  - What changed and why
  - How to test
  - Anything Derek must approve
- If blocked, stop and say exactly what is missing.

## Secrets

- Environment variables go in Vercel or a git-ignored `.env` file.
- If you find a secret in code, do not copy it — flag it in the PR.
