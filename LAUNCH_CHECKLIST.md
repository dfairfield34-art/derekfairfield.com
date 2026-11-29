# Launch checklist

Use this before anything on this site goes live or before changing a live page. Keep answers plain and honest. If a box needs Derek’s written approval, stop and ask first.

## Before you start

- [ ] I know exactly what is going live (which file or page).
- [ ] I am working on a branch named `cursor/short-task-name` (not on `main`).
- [ ] I have **not** spent money or signed up for a paid plan without Derek’s written approval.
- [ ] I have **not** changed DNS, domains, nameservers, or production settings.

## Content and brand

- [ ] Brand name in prose is **Two Valley Intelligence** or **Two Valley** (two words).
- [ ] Domains, handles, code, and package names use **TwoValley** (one word) where needed.
- [ ] Tagline used correctly: **Built Unlike Human**.
- [ ] **1Vibe** does not appear anywhere (retired name).
- [ ] Public page footer matches:

  ```text
  © [Year] [Brand] · A Fairfield Kr8tive LLC brand
  ```

- [ ] No invented or misspelled brand names.

## Technical check

- [ ] Page opens correctly on desktop.
- [ ] Page opens correctly on a phone-sized screen.
- [ ] Links and buttons do what they should (or clearly say “coming soon”).
- [ ] Forms do not leak secrets into the page source.
- [ ] No credentials, API keys, tokens, or `.env` files are committed.
- [ ] Build/tests were run if this project has them, and results are noted in the PR.

## Pull request

- [ ] PR starts with a plain-English summary.
- [ ] PR says what changed and why.
- [ ] PR says how to test.
- [ ] PR lists anything Derek must approve (DNS, paid plans, production, secrets, deletes, etc.).

## Go / no-go

- [ ] Derek has given written approval for any hard-stop items (money, DNS/production, secrets, pushing to `main`, deleting things you did not create).
- [ ] Ready to merge only after review — agents must **not** push to `main`.
