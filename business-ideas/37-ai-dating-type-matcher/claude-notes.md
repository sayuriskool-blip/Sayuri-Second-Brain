# AI Dating Type Matcher — Claude's notes (not Sayuri's ideas)

From a December 21, 2026 search, added at Sayuri's ask. Only AI products are listed, per Sayuri ("don't include stuff that isn't, like, done by AI"). Unverified search results; check before relying on them. Sayuri's own words are in [verbatim-prompts.md](verbatim-prompts.md).

## What already exists (AI only)
- FaceDate (NJIT research app, 2017): you upload faces you find attractive and it matches people on facial features. No sign it ever launched. https://bgr.com/lifestyle/digitally-desirable-dating-app-lets-users-upload-face-pics-they-find-attractive-5554470
- iris Dating: live app that learns your type from your likes and recommends people (4.5 stars, 5.8K ratings on the App Store). https://apps.apple.com/us/app/iris-dating-let-ai-find-match/id1446249319
- Tinderbox (2015): learned your type from your swipes, then swiped and opened chats for you. No longer around. https://techcrunch.com/2015/02/10/tinderbox
- Open-source auto-Tinder bots: train an AI on photos you like and auto-swipe with it. https://github.com/JTZ18/auto-tinder
- Hinge MCP (unofficial): lets Claude or ChatGPT read your Hinge inbox, draft replies, send with your approval and like profiles in Discover. https://mcpservers.org/servers/f0rr0/hinge-mcp
- Tinder MCP (unofficial): like, pass, super like and get recommendations; marked inactive. https://glama.ai/mcp/servers/@glassBead-tc/tinder-mcp-server

## The gap
Nothing found ties one learned "type" across all your dating apps and Instagram, or ranks people you could follow or message on Instagram by that type.

## Risks
- Bans: Match Group said in Nov 2026 that Tinder and Hinge restrict third-party AI agents that swipe or chat for users, with possible bans. https://techstory.in/tinder-and-hinge-ban-ai-agents-from-running-profiles-and-dating-on-users-behalf/
- Hinge's help page (updated Dec 10, 2026) says third-party automation breaks its terms and bans both users and the people who build or distribute the tools. https://help.hinge.co/hc/en-us/articles/49657802257683-Note-on-Third-Party-Automated-Tools
- Instagram: its terms bar collecting information in automated ways without permission, and its official API has no search of people by bio. Meta sued the scraper Voyager Labs in 2023 and disabled about 60,000 accounts. https://www.cnbc.com/2023/01/12/meta-sues-voyager-labs-over-scraping-user-data.html
- Scraping public pages while logged out held up against Meta in the Bright Data case (Jan 2024), but a tool that signs in as the user doesn't get that protection. https://techcrunch.com/2024/01/24/court-rules-in-favor-of-a-web-scraper-bright-data-which-meta-had-used-and-then-sued
- Face scanning without consent: Illinois's biometric law (BIPA) needs written consent before making faceprints; Clearview AI settled under it in 2022. Past crushes and strangers on Instagram haven't consented. https://aclu.org/press-releases/big-win-settlement-ensures-clearview-ai-complies-with-groundbreaking-illinois

## Safer versions
- Your own opt-in app (like iris), where everyone agrees to have their photos matched.
- A "type" feature pitched to a dating app to build inside its own product.
