# AI leverage Q&A notes — winter break prep

Dec 11, 2026 · @Sayuri Schey

These notes record the questions asked while planning winter break around AI-leverage skills and three projects (Spaces Mail, Thought Band, an AI study harness), each with its answer. Questions are paraphrased, not verbatim.

## The core takeaways

One idea runs through almost every answer: **trust checks, not the agent's judgment.** The five habits that apply to any AI user:

1. **Fresh sessions with handoff notes.** One task per session; progress lives in files, not in long chats.
2. **Claims labeled with evidence.** Every confident claim says what it rests on and what could still be wrong.
3. **Separate checks instead of debate.** One agent works; a check with real evidence (tests, sources, video) judges it.
4. **A workflow guardrail for coding.** Superpowers is the most-recommended one.
5. **Search for existing solutions before building.** Someone has usually built it already.

## Getting a reliable study plan from AI

**Q: If Claude asks enough questions and builds a study list, would a different company's AI given the same context produce the same list?**

Roughly, yes — the core would match, the details would not. Different AIs disagree mostly because the question is vague, not because they guess randomly. Concrete projects pin the answer down: an iOS app needs Swift and SwiftUI no matter who you ask.

- **Would match:** the top 5–8 must-learn topics and their rough order.
- **Would differ:** wording, how finely topics are split, and the optional extras.
- **How to make it reproducible:** tie every topic to a specific project need, separate "must" from "optional," and write the context as a standalone brief you can paste into another AI to compare.

## Project skills vs general AI-leverage skills

**Q: Learning only what my projects need feels different from getting better at using AI everywhere. Do I need to learn everything first (agent loops, orchestration, UI tools) before building?**

No. A small set of leverage skills speeds up every project, and the fastest way to learn them is on a real project. The four leverage skills:

1. Writing specs and instruction files agents follow.
2. Setting up checks agents run themselves (tests, simulator screenshots and video).
3. Running agents in parallel without collisions.
4. Picking which model gets which task, and getting second opinions.

A 24/7 agent loop only works when the agent can check its own work against a clear definition of "done." Without that, the loop produces more code, not a better product. "Perfect UI" is your taste, so it has to be written down first.

**Q: How do I use my Claude and ChatGPT plans cost-effectively?**

Use the coding tools included in your subscriptions (Claude Code, Codex) instead of paying per use through the APIs.

**Q: Are local models good enough, and what are "obliterated" models?**

Local models trail frontier models on long coding and computer-control tasks but are fine for cheap, private, simple jobs. The term is *abliterated*: models with refusal behavior removed. That does not make them smarter, and nothing in these plans needs one.

**Q: Would a local model let my computer act without permission prompts, since the OS can't tell it from me?**

No. macOS grants permissions (screen recording, accessibility) to the *app*, not to whichever model runs behind it. You approve each once. Claude's confirmations before risky actions are a separate safety check, and they protect you from an agent deleting something important.

## Agent control apps, overseers and picking models

**Q: What is T3 Code, and how does it compare with Orca and similar apps?**

They are control panels for coding agents, not models. Both are free and run on your existing Claude Code and Codex subscriptions. [T3 Code](https://github.com/pingdotgg/t3code) works from desktop, web or phone. [Orca](https://github.com/stablyai/orca) can send one prompt to several agents, each in its own copy of the code, so you keep the best result; it can also run agents on another computer over SSH (useful for an always-on Mac). No app is "best" for long — they change monthly. Judge them by your criteria:

- Works with both Claude and ChatGPT subscriptions
- Runs on Mac and Windows and controls the always-on Mac remotely
- Shows clearly which agent is working on what (visual organization matters to you)

Trial the top two for a day each, then commit.

**Q: Why not use an overseer agent that decides when to send a task to another AI?**

An overseer has to tell when an answer is bad, and it has the same blind spots as the agent it watches. The useful part is the **checks**: tests passing, a video showing no flicker, a successful build. Once those exist, the overseer can be simple rules, such as "if checks fail 3 times, send it to Codex with the error log." Build verification first, then the overseer.

**Q: How do I pick which model gets which task?**

Use one as your default. When stuck or unhappy with an answer, send the same task to the other, or run both side by side and keep the winner.

**Q: Do I need agents talking to each other in a group chat?**

No. Well-organized instruction files and specs matter far more, for building now and for a business later.

**Q: How do I work across an always-on Mac and my Windows laptop?**

The iOS simulator only runs on a Mac, so agents and the simulator stay there. Control them from the laptop through Orca or T3 Code, or with remote desktop.

## Verification and the Spaces Mail flicker bug

**Q: My agent loop keeps missing bugs like an email flickering from clear to opaque during a swipe, even with the simulator. How can AI catch that?**

Screenshots are single frozen frames; a flicker happens between frames. The agent needs video. [XcodeBuildMCP](https://github.com/getsentry/XcodeBuildMCP) lets an agent build and run the app, tap and swipe in the simulator, read logs, take screenshots and record the screen to MP4. The agent can then split the video into frames and check whether opacity jumps mid-swipe. "Let the agent see what you see" is the core verification skill.

**Q: Why was XcodeBuildMCP never recommended to me, even when I described the flicker?**

Coding agents work inside the task they are given: asked to fix a flicker, they edit code. They rarely question their own setup, and newer tools may be past their knowledge cutoff unless they search.

**Q: How do I make sure I'm always doing things the best way?**

Give agents a standing rule in the project instruction file, or package it as a "tool scout" skill run at the start of each project:

- Before a project or feature: search for current MCPs, skills and tools that help build *and verify* it, and recommend them before coding.
- If a bug survives two fix attempts: ask what tool would let you observe it directly (video, logs, a debugger), then search for it.
- Prefer free or local tools and say what each is for.

## Skills, plugins and tool discovery

**Q: What's the difference between an MCP and an API?**

An API is a door a service builds for programmers' code. An MCP is a standard plug that wraps tools so any AI agent can use them without custom code. XcodeBuildMCP is that plug for Xcode.

**Q: Are there skills or plugins every serious builder installs?**

A few have broad agreement; most do not. One review counted over 9,000 Claude Code plugins in April 2026, with about 100 production-ready — being picky is part of the skill. The closest to a default is [Superpowers](https://claude.com/marketplace/plugins/superpowers), which adds brainstorming, planning, test-driven development, debugging and code review so the agent stops rushing to code. It tops many independent "best plugins" lists.

**Q: How do I find tools like fastCRW that I don't know exist?**

Learn the **categories** a good agent setup needs, then search for the best free option in each:

| Category | Example |
| --- | --- |
| Web scraping | fastCRW (already using) |
| Browser control | Agents clicking through websites |
| Docs lookup | Up-to-date library docs instead of guesses |
| Simulator/device control | XcodeBuildMCP |
| UI components | 21st.dev-type libraries |
| Search, memory, notifications | Alerts when agents finish |

**Q: Is there a standard skill that marks fact vs opinion?**

Community skills exist but no standard. A typical one makes the agent attach confidence, evidence, ways the claim could still be wrong, and what it doesn't know. Some are huge and bloat context; pick a small one or use a 4-line rule.

**Q: Should every prompt use two sub-agents that answer separately and debate until they agree?**

Not as a default. A [2026 study](https://arxiv.org/abs/2605.00914) found debate used 2.1–3.4× more tokens than one agent correcting itself, for similar or worse accuracy, and [another](https://arxiv.org/abs/2509.05396) found adding a weaker agent can drag the answer below the strong agent alone. Debating agents drift toward agreeing, not toward the truth. Better: one agent works, a separate check uses real evidence. For important decisions, a second opinion from a *different* company's model is reasonable.

## Instruction files, context and sessions

**Q: Shouldn't there already be a standard way to set up instruction files instead of writing my own?**

Yes, mostly. Claude Code's `/init` writes a first CLAUDE.md by reading your project; AGENTS.md is the shared format most other coding agents read. Your job is to trim, not write from scratch.

**Q: How long is too long for an instruction file, and how does context bloat work?**

Everything in a session (instruction files, tool lists, old messages) competes for the model's attention. More irrelevant material means instructions are followed less reliably, and each turn gets slower and more expensive. The instruction file loads every session, so every line costs attention every turn. Keep it short and put details in separate files the agent opens only when needed. The same logic is why installing dozens of plugins hurts.

**Q: Should I tune auto-compact (400K vs 1M tokens), or trust the AI?**

Leave the defaults. Understand the concept — a 20-minute topic, not a week.

**Q: Is there a way to tell when a conversation has gotten too long?**

It's real and documented as "context rot": quality drops as the prompt grows, even well inside the context window. Signs: repeating fixes you rejected, forgetting earlier instructions, mixing old and new requirements. The standard fix is a habit, not a detector: one task per session, and a fresh session with a short handoff note when the signs appear.

**Q: Couldn't an overseer agent watch session quality and automatically start fresh sessions, so the coordinator doesn't spend attention on it?**

The right instinct; the usual solution is designing sessions never to get long:

- **Each task starts fresh.** The coordinator gives each job to a sub-agent with a clean context, which works, reports briefly and ends.
- **Progress lives in files.** A progress file records what's done, what failed and what's next; any new session picks up from it.
- **The coordinator reads summaries only,** so its own context stays small.

The Ralph Loop is a popular pattern built on this. Mechanical warning signs (context past a set size, the same test failing three times, a rejected fix suggested again) can trigger **hooks** — small scripts that run automatically — to write a handoff note and restart. That is a cheap, reliable overseer.

## Trusting AI answers

**Q: How can I trust Claude's recommendations when a human expert talks to many people, and Claude had me reinventing things that already exist?**

Don't take any AI on faith; ask for evidence the way you'd judge a person:

- **Adoption proof:** how many people use it, and how many independent reviewers recommend it.
- **Opinion marked:** which parts are established practice and which are the AI's judgment.
- **Cross-check:** give another AI the same brief and compare the must-have lists.
- **Trial it:** a day of real use beats any review.

A human reviewer still adds something AI can't. Options: the spring AI practicum instructor, USC faculty office hours, student AI and startup clubs, and the Discord communities for tools like Orca and T3 Code.

**Q: Should I have used Fable instead?**

Maybe a bit better, but the mistake was skipping the search for existing solutions, not a lack of intelligence. A bigger model without that habit makes the same mistake.

**Q: What did "design questions won't get answered by talking" mean?**

Two kinds of questions differ:

- **"Does something exist for X?"** Always worth asking — these found Superpowers, XcodeBuildMCP and Hermes.
- **"How exactly should I design X before trying it?"** Diminishing returns. Running the setup for a day reveals the real problems, as the flicker bug did.

**Q: What about a comment saying to use VS Code with an overseer session that monitors others, hands off instructions, and starts a new session per task group?**

Mostly good, and it matches the coordinator pattern. Adjustments:

- VS Code isn't required; Orca and T3 Code do the same with more organization.
- Sessions can't see each other by default, so "monitor to avoid collisions" is weak. The standard fix is structural: each agent works in its own copy of the code (git worktrees).
- It leaves out state kept in files and verification, without which the coordinator just passes along unverified claims.
- It's one person's workflow with two likes — a data point, not a standard.

## GitHub repo standards for Spaces Mail

**Q: How do I know my AI is setting up the Spaces Mail repo to industry standards, without asking it to re-audit every few weeks?**

The standard is automatic checks on every change, so the agent can't drift without something failing. Set up once:

- **.gitignore** from GitHub's Swift/Xcode template, so build junk and secrets never get committed (critical for an email app's sign-in keys).
- **Linter and formatter** (SwiftLint, SwiftFormat) to enforce consistent style.
- **CI with GitHub Actions:** every push builds the app and runs tests.
- **Branch protection:** nothing merges into main unless checks pass.
- **Dependabot and secret scanning,** free GitHub features for outdated packages and leaked keys.

An agent can do all of it in one session from the prompt: "standard repo hygiene for an iOS project: gitignore, SwiftLint, GitHub Actions CI, branch protection, Dependabot, secret scanning."

For what rules can't catch (architecture, dead code, concurrency bugs), run an audit skill before milestones. Example: [ios-code-audit](https://github.com/jazzychad/ios-code-audit), a read-only review that writes CODE\_AUDIT.md with file-and-line citations. It has a few hundred installs, and similar Swift review skills compete with no clear winner.

## Voice and computer control

**Q: I want to press a hotkey and tell my computer to do things (arrange windows, play a Spotify playlist) without opening a chat. Is that easy?**

The basics take an afternoon:

- **[Clicky](https://github.com/farzaa/clicky) on the Mac:** free, open source, voice plus screen-aware help; the newer version can launch agents.
- **Window layouts on one key:** Raycast or Apple Shortcuts on Mac, PowerToys on Windows.
- **Voice typing anywhere:** built in (dictation on Mac, Win+H on Windows).
- **Playlists:** a Spotify shortcut or connector.

**Q: Couldn't the AI just use scripts and snap layouts instead of dragging windows, move my Mac's work onto Windows, run on my 4090, and spot repeated tasks to turn into shortcuts?**

Yes — each design is sound; the work is connecting the pieces.

- **Scripts over clicking:** a script can set any window to an exact position and size (AutoHotkey or PowerShell on Windows, Hammerspoon or AppleScript on Mac). Coding agents with terminal access already work this way.
- **Mac → Windows:** works for anything transferable (links, synced files, docs). Mac-only apps and the iOS simulator need a remote desktop view instead.
- **Local model on the 4090 (24GB):** runs mid-sized open models (around 30B parameters, compressed) well enough for speech-to-text, simple commands and routing; not for hard multi-step coding. Use a **hybrid**: local for quick commands, Claude or Codex for hard tasks.
- **Proactive shortcuts:** log every request to a file; once a day a fresh session groups repeats and proposes scripts to approve.

This system exercises nearly every leverage skill (hooks, scripts, local models, routing, state in files, orchestration), so it could double as a week-1 practice project.

**Q: Doesn't a voice-control system like this already exist?**

Yes, several, none dominant yet:

| Tool | Platforms | What it does |
| --- | --- | --- |
| [Fazm](https://fazm.ai) | Mac | Free, open source; puts Claude Code and Codex behind a voice hotkey with browser and app control |
| [echo agent](https://echoagent.dev) | Mac; Windows in beta | Hotkey voice agent; answers, reads screen, hands coding to Claude Code or Codex; phone remote; closed source |
| [Voice.AI](https://github.com/Mohit-jpg-dot/Voice.AI) | Mac; Windows in preview | Controls apps, browsers, terminals; can run fully offline with Ollama + Whisper |
| Claude computer use | Mac, Windows | Built into the Claude app on paid plans |

None covers the full vision (scripts first, Mac and Windows as one system, proactive shortcuts). One builder of a fully local version found speech-to-text easy and turning text into commands the weak link with a small model, which supports the hybrid approach. Next step: trial Fazm or echo agent for a day; what they lack becomes the build list.

## Second brains

**Q: Some people save every AI conversation across all AIs into a searchable second brain. Do I need one, and how would I set it up properly?**

Not this break. Saving everything usually fails: raw transcripts are mostly dead ends and rejected ideas, and an AI searching them pulls in outdated material — the same problem as context rot. What's worth keeping is the distilled version.

- **Already in place:** Claude's memory and past-chat search, ChatGPT's memory, and the hand-picked "Things to remember" doc and AI resources list.
- **Worth building now, per project:** `decisions.md` (what was chosen and why) and `lessons.md` (mistakes not to repeat), which agents read each session and maintain themselves.
- **Later:** a cross-AI setup (for example, Obsidian connected to agents) once you notice re-explaining the same context or hunting for something figured out months ago.

## Shared context across AIs

**Q: Does T3 Code give different companies' models shared context on the same project, or does it all depend on the GitHub repo?**

T3 Code doesn't share memory between agents; it starts each tool and shows their output in one interface. The standard way to share context is files:

- **Per project:** AGENTS.md, the open cross-tool standard read by Codex, Cursor, Copilot, Gemini and others. Claude Code reads it when a project has no CLAUDE.md (since September 2026). Common setup: shared rules in AGENTS.md, plus a CLAUDE.md that imports it (`@AGENTS.md`) and adds Claude-only rules.
- **Things every AI should always know:** each tool's global file, `~/.claude/CLAUDE.md` for Claude Code and `~/.codex/AGENTS.md` for Codex. Keep one master file and point the others at it.
- **Past work:** progress, decisions and lessons files in the repo, read by whichever model opens the project next.
- **Skills:** a shared SKILL.md format works across Claude Code and Codex.

Live shared-memory layers over MCP exist but are still mostly experimental. Instruction files are context, not enforcement, so checks still matter.

**Q: Is there an industry-standard plugin for keeping one master instruction file in sync across tools?**

There's no single standard; several small competing tools do it, such as [rulesync](https://github.com/kierr/rulesync) and a few different projects all named "agentsync" (for example [dallay/agentsync](https://github.com/dallay/agentsync), which uses symlinks). For the global "things all AIs should know" file, the simplest method is a **symlink**: one command makes `~/.codex/AGENTS.md` point to `~/.claude/CLAUDE.md`, so editing one updates both. That's what most of these tools do underneath. A sync tool earns its place later, if you use 3+ agents with different file formats per project.

## Parallel agents on one machine

**Q: Can the always-on Mac host several real virtual desktops, so multiple agents can work in parallel and stay logged in to USC (which fails in cloud browsers)?**

Partly. Apple's license caps a Mac at **two macOS virtual machines running at once**, enforced by macOS. Tools: [Cua/Lume](https://github.com/trycua/cua) (built for AI agents), Tart, UTM. Each VM is a separate Mac; sign in to USC and approve Duo once, and it stays logged in. The gaming PC (i9 + 4090) has no such cap for Windows or Linux VMs. Cloud browsers fail USC sign-in because each one is a brand-new, unknown device with no saved session.

**Q: Do parallel agents still have to share one mouse?**

No. Background computer use, where each agent gets its own cursor, now exists:

| Tool | Platforms | Notes |
| --- | --- | --- |
| Claude background computer use | Mac | Claude Code and Cowork; Pro/Max plans; beta (Sept 2026) |
| Codex app computer use | Mac | Several agents at once in the background (April 2026) |
| [agent-desktop](https://github.com/vercel-labs/agent-desktop) (Vercel Labs) | Mac, Windows, Linux | Free, open source; each agent has its own cursor |
| [mac-cua](https://github.com/hyprcat/mac-cua) | Mac | Free, open source MCP server; works in the background |
| ShadowCursor | Mac | Own cursor, keyboard and clipboard per agent |

So one Mac can run several agents at once without VMs. VMs are still useful for isolation: separate logins, a safer place for risky tasks, and apps that only allow one window. Clicky's newer version also spawns background agents; no "Clicky swarm" product turned up in a search.

## Running agents without constant approvals

**Q: How do I make agents run autonomously without permission prompts, in general?**

Both main tools now have a middle setting between "ask about everything" and "no safety at all."

| Tool | Setting | What it does |
| --- | --- | --- |
| Claude Code | **Auto mode** | A second model (a classifier) reviews actions instead of you, blocking dangerous ones and letting the rest run. Generally available since July 2026; the default starting mode from v2.1.283. |
| Claude Code | Allowlists | Pre-approve specific commands you run constantly (for example, builds and simulator commands). |
| Claude Code | `--dangerously-skip-permissions` | Turns off nearly all checks. Anthropic says to use it only in isolated environments. |
| Codex | **Auto preset** (default) | Reads, edits and runs commands inside the project folder without asking; asks only to leave the folder or use the network. |
| Codex | Auto-review | Sends eligible approval prompts to a reviewer agent instead of you. |
| Codex | Full access / `--yolo` | No sandbox and no approvals; not recommended. |

Practical setup: update Claude Code, use auto mode, allowlist your recurring commands, and run anything risky in a VM. Switching to Codex is not needed just for fewer prompts. Without approvals, instruction-file rules ("don't push without asking") become suggestions, so keep git and the automatic checks as the real safety net.

**Q: Can T3 Code automatically send a task to ChatGPT when Claude refuses?**

No built-in feature for this turned up. Existing fallback tools (Claude Code's fallback models, gateways like LiteLLM or OpenRouter) switch on outages and rate limits, not refusals. A fork of T3 Code has an open proposal for an orchestrator thread that can hand work to child threads on any provider, which would make this possible.

Ways to build it now:

- **A Claude Code hook** that runs when Claude finishes, checks the reply for a refusal, and passes the same task to Codex (`codex exec`).
- **A simple orchestrator rule:** "if the Claude worker refuses or fails checks twice, rerun the task on Codex."

One limit: ChatGPT has its own rules, so a fallback helps with over-cautious or misunderstood refusals, not with things both companies block.

## Spaces Mail: still to look into

These came up but haven't been researched yet.

- [ ] **Running many iPhone simulator tests at the same time:** how to run parallel simulators for agent testing, and what limits that on the Mac.
- [ ] **Getting an Apple-quality UI:** how to get agents to build UI that matches Apple's own apps (system components, animations, design guidelines), and where 21st.dev-type libraries fit for an iOS app.

## Optimization stage

Before going back to Spaces Mail, set up the general tools and understanding that make all future building faster. Suggested time limit: about two weeks, so it doesn't expand forever. Project-specific tools (for example, general tools for anyone building an iOS app) get looked into later, right before each project.

### Done when

- [ ] One control app connects all AI subscriptions (pick T3 Code, Orca or another after a one-day trial each).
- [ ] Universal skills, plugins and MCPs installed: Superpowers, the tool-scout rule, and the toolkit categories.
- [ ] Shared context set up: one global master file for every AI, AGENTS.md + CLAUDE.md per project.
- [ ] Fewer approvals: Claude Code auto mode and allowlists for recurring commands.
- [ ] A simple second brain exists (see below).
- [ ] Lazily built: hotkey + voice, scripts before clicking, cross-machine control of the Mac, proactive shortcut suggestions, and a Claude-refuses-then-Codex fallback.
- [ ] **Test iPhone control and integration on Windows before deciding on the Mac:** try [iDesktop](https://github.com/realxhabib/iDesktop) for a floating, resizable iPhone window, mouse/keyboard control and two-way text/image clipboard; [Mirract](https://github.com/RayrenSX/iPhoneMirror) for file transfer and AI automation via local API/MCP; and [LocalSend](https://localsend.org/) for free wireless file transfers. Compare with native Mac iPhone Mirroring on responsiveness, wireless reconnection, clipboard in both directions, drag-and-drop/file transfer, and whether the phone must stay unlocked. Check iOS-version compatibility (iDesktop HD requires iOS 27+) and review third-party permissions before trusting the phone to these tools. All three are free/open source; exact feature parity and speed are still to be tested. If Windows covers daily needs, consider keeping a Mac primarily for Xcode/iOS testing.
- [ ] Core concepts understood: verification and checks, context rot and fresh sessions, instruction files, MCP vs API, coordinators and sub-agents, parallel agents and background computer use, local vs cloud models.

### Simple second brain

- **One repo:** turn the biz-ideas repo into the second brain; private, text only. Clone it once per machine, then pull and push to sync.
- **README as the index:** a one-line overview of each folder, so agents open only the folder that's relevant. AGENTS.md tells agents to start from the README (CLAUDE.md imports it).
- **Folders:** `business-ideas/` (one file per idea), `winter-break-2026/`, `ai-learning/` (to learn, learned, want to do; updated as you go), `inbox.md`.
- **Keep out:** passwords, keys and ID numbers. Everything in the repo gets sent to whichever AI reads it.
- Any idea that becomes real code gets its own repo.
- Obsidian is optional: the same folder can be opened as an Obsidian vault later for nicer browsing. No separate research needed.
- The "Things to remember" Claude Doc stays as it is.

### Questions to settle

- **Local models:** test them on the gaming PC (RTX 4090 with 24GB of graphics memory, plus 64GB of system RAM; roughly 100B-parameter compressed models fit, slower when split across both). Learn what's actually worth running locally: privacy, unlimited simple tasks, transcription. Open models trail the top closed models by about four months on average, but what fits at home is a smaller tier.
- **Gaming PC:** keep it as the local-model lab during this stage; decide on selling or upgrading afterward.
- **Truffle (Deepshard):** $1,999 preorder, 128GB memory, shipping planned for January 2027; the overnight self-training claim isn't confirmed in its technical docs. Revisit after real reviews.
- **Mac:** return the current Mac within its 60-day window. Decide later between a MacBook and a Mac mini for the always-on machine, based on how it gets used. The Lenovo laptop stays.
- **School files:** GoodNotes stays for handwritten notes. Check whether OneDrive just needs better search, pinned folders or an AI file-finder.

### Later, after this stage

- `about-me/` folder in the second brain with broad life context.
- AI access to iMessages and Instagram DMs (search for existing tools first). Truffle's "connects to everything" pitch is related.
- NotebookLM: study it for features to borrow when building the AI study harness.

## Lessons about the process, and plan buckets

**Q: The whole conversation implied AI should search for existing solutions first. Why didn't Claude?**

Whenever it felt confident, Claude reasoned from what it already knew instead of searching, even though the expectation was clear from context. It is the same failure discussed for agents: an expectation stated mid-conversation is weaker than a standing rule. The fix is the same too — make "search for what exists before calling something hard or missing" a standing instruction.

**Q: Does anything already turn repeated tasks into reusable shortcuts on its own?**

[Hermes Agent](https://hermes-agent.nousresearch.com/docs) (Nous Research, open source) creates skills from experience and improves them with use. It appears to run on per-use API access rather than your subscriptions, so check the cost.

### Plan buckets so far

Time per item is still to be decided.

- **Week 1 setup:** the five universal habits; tool-scout rule; Superpowers; XcodeBuildMCP with video checks; Spaces Mail repo hygiene; trial Orca vs T3 Code; easy computer-control set (Clicky, window-layout hotkeys, Spotify shortcut); fresh-context loop with progress files; **shared context setup** (one global master file symlinked for Claude Code and Codex, AGENTS.md + CLAUDE.md import per project); **fewer approvals** (Claude Code auto mode, allowlists for recurring commands); **parallel agents** (try background computer use on the always-on Mac; add VMs only if isolation is needed).
- **Buildable this break:** the voice-control system, including cross-machine control (a Claude Code session that reaches the Mac over SSH to see and act on it) and proactive shortcut learning (request log + daily review session). Trial Fazm or echo agent first. Also a Claude-refuses-then-Codex fallback hook.
- **Project weeks:** Spaces Mail, Thought Band, AI study harness.
- **Later, not this break:** a cross-AI second brain; multi-agent overseers beyond simple hook rules.
