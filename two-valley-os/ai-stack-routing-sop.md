# SOP: AI Stack Routing
**Owner:** Derek Fairfield · **Home:** Two Valley OS (internal) · **Status:** v1 draft

**Goal:** Stop re-explaining context to every model. Send each job to the right model, log the result in one place.

## 1. Routing table

| Job | Use | How it connects | Output goes to |
|---|---|---|---|
| Long docs, SOPs, builds, code | Claude | Claude Projects or MCP; paste context or point at Drive | Drive / repo |
| Fast brainstorming | ChatGPT | Custom GPT or file upload (upload SOP or Pipeline export) | Research Sheet |
| Anything living in Drive/Docs | Gemini | Google account link (enable the connection) | Research Sheet |
| Long technical deep dives | DeepSeek | Web or API | Research Sheet (copy result in) |
| Idea capture | Muse | Export or share link | Research Hub (paste summary) |
| Quick second opinion, real-time check | Grok | Already connected (verify, see checklist) | Research Sheet |

## 2. Decision rule (30 seconds)
1. Is it long, structured, or code? **Claude.**
2. Does it need what's already in Drive? **Gemini.**
3. Is it a raw idea? **Muse**, then summarize to the Hub.
4. Do I need a second opinion or live info? **Grok.**
5. Technical rabbit hole? **DeepSeek.**
6. Just riffing? **ChatGPT.**

## 3. Handoff rule
Every result gets a 3-line summary pasted into the Research Sheet:
`Date | Model | Question | Answer in one line | Link or file`
No summary logged = it didn't happen.

## 4. Setup checklist
- [ ] Claude: create a Project, add this SOP as project knowledge
- [ ] ChatGPT: create a Custom GPT, upload this SOP
- [ ] Gemini: enable Google account link, confirm it sees the Drive folder
- [ ] DeepSeek: bookmark web app (API only if needed; no keys in the repo)
- [ ] Muse: confirm export or share link works
- [ ] Grok: verify the connection actually works (the original note only says "already connected")
- [ ] Create the Research Sheet (columns above) and the Research Hub; link both here: `TODO`

## 5. Open items (Derek decides)
- Link the real Research Sheet and Hub URLs.
- Cost column per model (which are paid, which free).
- Which one job moves money first (client delivery? tool spend cut?).

Rules: never paste credentials into any model; no spend or DNS/production changes without Derek's approval.

© 2026 Two Valley Intelligence · A Fairfield Kr8tive LLC brand
