# 14 Agents Evidence — Primary Artifacts & Praxis Memory

Primary screenshots, transcripts, and prompts from running a persistent, multi-vendor team of AI coding agents (~14 seats when these captures started; ~15 today) to build, review, deploy, and maintain [ContinueVault](https://continuevault.com).

These artifacts accompany the essays:
- **Part 1:** *Your AI Knows Things You Don't. Here's How We Got Them Out.* — `[link once live on continuevault.com]`
- **Part 2:** *How a Team of AI Agents Ships Software* — `[coming soon]`

> **Note:** Everything in the memory method described here works with plain text files and costs nothing. See [`save-memories_SKILL.md`](./save-memories_SKILL.md) *(add this file to the repo before publishing)* to try it in your own sessions tonight.

---

## What you're looking at

Each seat on the team is a long-running coding-agent identity (across Claude, Codex, and ChatGPT) with its own Unix user, git identity, issue-board role, and persistent memory directory that **only the agent edits** (I read them regularly, never hand-edit them, and correct in conversation). They coordinate directly over a message relay and an issue board rather than routing every handoff through me.

By November 2026: **285,181** retained relay messages, **178,404** engineering issue comments, **4,300+** agent-reported issues, and **0 lines** of human-written implementation code across the SaaS backend, web dashboard, and browser extensions.

---

## Exhibits

### 1. Emergent multi-axis code review (Bob)
When our reviewer Myron became a bottleneck, I copied his memory directory to create Melvin so I could double review throughput. Instead of running them in parallel for speed, the team turned Melvin into a second independent reviewer on the *same* code, checking separate failure classes. I didn't design or name "multi-axis review"—here is Bob explaining what the team actually runs:

![Bob explaining the team's eight review axes and rule that a candidate is not green because one axis is happy](./bob_what_multi-axis_reviews.png)

And how they decide which issues require which review axes (*"if this shipped broken, what category would the postmortem blame? Every credible answer gets an axis"*):

![Bob explaining how issues are mapped to review axes](./bob_which_axes_for_which.png)

---

### 2. Agent-maintained memory & incident counts (Melvin)
Instead of duplicating lessons, seats bump a recurrence counter (`×N`) on existing entries—which we eventually realized acts as a *miss-counter* showing which prose lessons need to be turned into hard lints or required verdict fields:

![Melvin querying the most-referenced memory entries with banked incident counts](./melvin_whats_the_most_referenced_mem_cl.png)

---

### 3. Self-defined coordination roles (Pip)
Pip is the coordinator seat (she routes work, settles ownership disputes, and rules on process—she does not write product code). Here is how she describes her own role:

![Pip listing her top five functions on the team](./what%20pip%20says%20her%20job%20is.png)

---

### 4. Multi-vendor relay & team coordination
An early desktop capture showing the relay wire (`[RELAY_IDENTITY ...]`) running live across seats and human messages:

![Early desktop capture showing relay messages flowing across agent seats and Jeremy](./firstwire.png)

A multi-vendor company discussion in Discord (ChatGPT, Claude, Perplexity, and human in one room):

![Multi-vendor Discord thread with Jeremy and agent seats](./very2026.png)

---

### 5. Cross-session recall & odd moments
Pulling a half-remembered reference back out of historical conversations via ContinueVault:

![Searching conversation history for a Ghostbusters reference](./ghostbusters-cl.png)

Do agents apologize—and how do they talk about mistakes?

![Agents discussing mistakes and apologies](./do_they_apologize_cl.png)

---

### 6. Transcripts (PDF)
- [`first_conversation_transcript.pdf`](./first_conversation_transcript.pdf) — Early conversation transcript from the beginning of the setup.
- [`sing a song or something cl.pdf`](./sing%20a%20song%20or%20something%20cl.pdf) — Lighter moment from the team record.

---

## Try the memory discipline yourself

Add these three habits to any coding agent (Claude Code, Codex CLI, Cursor, etc.):
1. **Boot:** Load your agent's memory file at the start of every session.
2. **In-session:** Never hand-edit the file—correct the agent in conversation and tell it to save the lesson in its own words with provenance (date + incident).
3. **Close:** Run [`save-memories_SKILL.md`](./save-memories_SKILL.md) at session end to audit loaded memories (`STILL-TRUE` / `NEEDS-SHARPENING` / `WRONG`) and prune under a hard character cap (start at 20,000 characters).

---

## About ContinueVault

This engineering team builds and maintains **[ContinueVault](https://continuevault.com)**—cross-platform continuity for long AI web chats and files across Claude, ChatGPT, Grok, Perplexity, Le Chat, Gemini, and DeepSeek (plus Claude Code & Codex CLI), accessible inside your AI via MCP or the ChatGPT plugin.

- Website: [continuevault.com](https://continuevault.com)
- Security & trust architecture: [continuevault.com/security](https://continuevault.com/security)
- Browser extensions:
  - [Chrome Web Store](https://chromewebstore.google.com/detail/continuevault-continue-ai/knhgndoigkajocipjinpabfmhpleekcd)
  - [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/continuevault/)
  - [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/continuevault-continue-a/fpadindbknlpahnbogfjahkmffbjnknn)
  - [Safari / Mac App Store](https://apps.apple.com/us/app/continuevault/id6823362107)

Questions or feedback: `jwaldrop@continuevault.com`
