# derekfairfield.com

Public site work for **Two Valley Intelligence** (a Fairfield Kr8tive LLC brand). Tagline: **Built Unlike Human**.

Right now this repo holds a simple landing page for the book *Don’t Panic, Coach!*

## What’s in this repo

| File | What it is |
|------|------------|
| `dont-panic-coach.html` | The book landing page (open this in a browser) |
| `AGENTS.md` | Rules for AI coding agents helping on this project |
| `LAUNCH_CHECKLIST.md` | Plain-English checklist before anything goes live |
| `README.md` | This setup guide |

## Beginner setup (local preview)

You do **not** need Node, npm, or a build step for the current page.

1. Clone or download this repository.
2. Open the project folder on your computer.
3. Double-click `dont-panic-coach.html`, **or** open it from your browser’s File → Open menu.
4. You should see the “Don’t Panic, Coach!” coming-soon page.

Optional (nice for testing forms and local links):

```bash
cd /path/to/derekfairfield.com
python3 -m http.server 8000
```

Then visit `http://localhost:8000/dont-panic-coach.html` in your browser.

## Making changes safely

1. Never work directly on `main`. Create a branch named like `cursor/short-task-name`.
2. Edit only what you need.
3. Open the HTML file in a browser and check the page still looks right.
4. Open a pull request. Put a plain-English summary at the top.
5. Do **not** push to `main`, change DNS/domains, or add secrets without Derek’s written approval.

## Secrets and env vars

- Do not put API keys, tokens, or passwords in code or commits.
- If you need env vars later, use Vercel project settings or a local `.env` file that is git-ignored.
- If you spot a secret already in the repo, stop and flag it in the PR — do not copy it.

## Going live

Before publishing or changing anything public, follow [LAUNCH_CHECKLIST.md](./LAUNCH_CHECKLIST.md).
