# Instructions for AI agents

This repo is Sayuri's second brain. It is private and text-only.

## Reading
- Start from `README.md`. Open only the folder relevant to the task; each folder has its own `README.md` index.
- Don't read the whole repo to answer a narrow question.

## Writing
- `business-ideas/`: record Sayuri's own words verbatim, in chronological order. Don't add AI-generated suggestions or replies. New idea → new numbered folder with `verbatim-prompts.md`, and a row in `business-ideas/README.md`.
- `ai-learning/`: when something on `to-learn.md` is learned, move it to `learned.md` with the date and a one-line takeaway. New wants go in `want-to-do.md`.
- Item format in `to-learn.md` and `want-to-do.md`: `- [ ] **Title** — one-sentence description. [Research ↗](link)` (use `Plan it ↗` in `want-to-do.md`). The link is `https://claude.ai/new?q=` plus a URL-encoded prompt that carries the details and context, so the bullet itself stays brief. Learning prompts ask to search first and end with a one-line takeaway; build prompts ask to search for existing tools before suggesting anything be built.
- `sayuri-context-for-agent/` (formerly "Why I Want to Work with AI"): placeholders only here. The full text lives in the private repo `sayuriskool-blip/temp-priv` (folder `why-i-want-to-work-with-ai/`); add new reasons and verbatim notes there, and add only the reason's title with the placeholder line here.
- `inbox.md`: quick captures. When sorting, move each item to the right folder and delete it from the inbox.
- When adding a new top-level folder, add a row to the index in `README.md`.
- Keep files short and scannable. Prefer editing an existing line over appending duplicates.

## Never store here
Passwords, API keys, tokens, ID numbers or account numbers. Everything in this repo may be sent to whichever AI reads it.

## Code
No code in this repo. An idea that becomes real code gets its own repo; link to it from the idea's folder.
