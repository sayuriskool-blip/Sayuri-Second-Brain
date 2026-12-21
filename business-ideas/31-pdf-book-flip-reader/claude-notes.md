# PDF Book Flip Reader — Claude's notes (not Sayuri's ideas)

From a December 20, 2026 conversation, added at Sayuri's ask ("add those ideas to the repo"). Claude's general read, not legal advice; check before relying on it. Sayuri's own words are in [verbatim-prompts.md](verbatim-prompts.md).

## What Apple would allow
- A plain "import from a link" button would likely pass: many reader and file apps let you paste a link to a PDF and download it, and Apple treats that like a browser.
- An AI built to pull books from piracy sites probably wouldn't: App Store rule 5.2 bans apps that help people get content they don't have rights to. If the AI knows piracy sites, digs past their download pages, or the listing hints at free books, review would likely reject it or pull it later.
- Safe version: the user pastes a direct PDF link and the app just fetches it, with no site-specific smarts.
- Making the finder free lowers the risk, but sites that point people to pirated copies can still get takedown notices whether or not they charge.

## If people are bad at finding PDF links
- Make import easy instead of having the app hunt for copies.
- Share sheet: the user taps Share on any page or file in Safari and picks the app, so they never need the direct link. Most reader apps work this way.
- Built-in free catalog: search legal free sources like Project Gutenberg, Standard Ebooks and Internet Archive's public domain books inside the app. Covers a lot of classics and school reading.
