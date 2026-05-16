# Working with AI — LUISS MBA Workshop

Outline of the deck (May 6, 2026, LUISS Business School, MBA Full-Time 35).
18 slides, English. Block 1 of the day — *Knowledge Architecture* (1h, Marco Galluccio).
Designed as a seed for reconstruction in Claude Design with the Urbe Hub design system.

## Visual identity (reference)

- Background cream `#F8F6EE`, black headlines, dark-grey body
- Accent: gradient pink → purple (`#CC2B5E` → `#753A88`)
- States: green `#16a34a`, orange `#d97706`, red on negative badges
- Type: Poppins (display, weight 800–900) + JetBrains Mono for code/format
- Pattern: full-viewport sections, scroll-snap, uppercase tracked eyebrow, footer with author + slide number
- Cover slides on pink→purple gradient with white title; interior slides on cream

## Structure

18 slides, two cover slides (slide 01 opening, slide 18 demo transition) + 16 content slides.
Recurring footer on every slide: `Marco Galluccio · Urbe Hub · NN`.

---

## Slide 01 — Opening cover

- **Eyebrow:** Workshop · May 6, 2026 · LUISS MBA FT 35
- **Title (XL white on gradient):** Working with AI
- **Subtitle:** Context, memory, and how the new tools change the way we work

## Slide 02 — The passive tools

- **Eyebrow:** Starting point
- **Title:** The tools we use every day
- **Layout:** split. Left: tool list with icon (Mail, Drive, Web search). Right: "problem" card with bullets.
- **Right card bullets:**
  - No memory
  - No automation
  - Slow, clunky search
- **Card payoff:** Every time, you start over.

## Slide 03 — AI today

- **Eyebrow:** How we use AI today
- **Title:** Three ways we use it.
- **Layout:** 3 numbered blocks, each with a red "limit" badge:
  - **01 · Single chat** — One question, one answer. Close the window. Tomorrow you start from scratch. → *No continuity*
  - **02 · Automatic memory** — Many chats, unified memory. The AI feels sharper, but you don't control what it remembers. → *No control*
  - **03 · Projects** — You upload your documents. The base stays frozen while your work moves on. → *Fixed memory, doesn't evolve*

## Slide 04 — Two problems to solve

- **Eyebrow:** Two knots to untie
- **Title:** AI has two problems.
- **Layout:** 2 side-by-side cards with A/B eyebrow
  - **A · Context** — The AI starts without knowing who you are, how you write, what you do. The answer is generic.
  - **B · The chat that grows long** — The longer the chat, the more the important details get compressed. Quality degrades.
- **Payoff:** Solving only one isn't enough.

## Slide 05 — Context changes everything

- **Eyebrow:** Problem A · context
- **Title:** Context changes everything.
- **Layout:** two-column comparison (without context / with context). Same prompt, two outputs.
  - **Shared prompt:** "Write a strategic recommendation for the board."
  - **Without context (red badge "Generic answer"):** "Dear Board Members, we recommend pursuing strategic growth opportunities in our key markets and reallocating resources to high-potential segments..."
  - **With context (green badge "Precise answer"):** "Dear Board, in light of Q3 margin compression in the DACH region and Competitor X's recent move into our mid-market segment, we recommend reallocating €2.4M from brand spend toward direct-sales coverage in Munich and Hamburg..."

## Slide 06 — The chat that grows long (tokens)

- **Eyebrow:** Problem B · the long chat
- **Title:** The window fills up. Context gets compressed.
- **Layout:** 3 rows with a progressive colored bar
  - **Start of chat** — green bar — *Full precision*
  - **Long chat** — orange bar — *Compression begins*
  - **Full chat** — pink bar — *Details lost*
- **Caption:** **Tokens** are the units the AI reads. When the window is full, **it compresses the past**. And it loses important details.

## Slide 07 — Ecosystem (chat ↔ context cycle)

- **Eyebrow:** The agentic model
- **Title:** A self-feeding ecosystem.
- **Layout:** circular diagram with two nodes (CHAT on top, CONTEXT on bottom) connected by two curved arrows.
  - Right arrow (context → chat): "feeds"
  - Left arrow (chat → context): "enriches"
- **Payoff:** Context feeds the chat. The chat enriches the context. **And you start again, richer every time.**

## Slide 08 — The agent acts on the folder

- **Eyebrow:** The new capability
- **Title:** The agent acts on the folder.
- **Layout:** 3 columns with arrows
  - **Messy** — pile of randomly rotated files: `market-report.pdf`, `board-deck.pptx`, `notes.md`, `email.txt`, `customer-data.csv`
  - **Agent** — robot icon
  - **Organized** — folder tree: `folder/ ├── reports/ ├── memos/ ├── notes/ └── archive/`
- **Payoff:** It reads, edits, updates. **It evolves the folder.**

## Slide 09 — You already have the context

- **Eyebrow:** Where the context lives
- **Title:** You already have the context.
- **Layout:** "bubble cloud" floating top and bottom, with 3 source cards in the middle
  - **Source cards:** Drive · Mail · Old chats
  - **Bubbles** (a mix of useful + stale, the stale ones styled "bad"):
    - Q3 margin report 2025 · Old CFO memo *(bad)* · DACH market sizing · Project Atlas brief
    - Outdated TAM 2022 *(bad)* · Customer NPS Q1 · Competitor pricing 2023 *(bad)* · Strategic memo 2024 · Previous MD's framing *(bad)*
- **Payoff:** It's scattered. **It needs to be collected, organized, made readable for agents.**

## Slide 10 — The integrations

- **Eyebrow:** The integrations
- **Title:** Everything inside your folder.
- **Layout:** horizontal 3-step flow with arrows
  - **Sources** (3 badge cards):
    - GDrive · Google Drive — Docs, sheets, slides
    - PDF · Files and documents — Reports, memos, archives
    - Web · Sites and pages — Industry data, regulators, portals
  - **→ Agents (read it)**
  - **→ Outcome:** Information is organized. No copy-paste. Starts from your real work.

## Slide 11 — Two file formats

- **Eyebrow:** Two formats
- **Title:** Files for humans, files for agents.
- **Layout:** 2 side-by-side cards
  - **For humans:** PDF · DOC · PPT (mono font) — Readable, formatted, designed for you. Agents read them, but with friction.
  - **For agents:** Markdown (.md) (mono font, pink→purple gradient) — Plain text, structured, efficient. Agents read it without filters, in full.
- **Payoff:** The KB is your context, **translated into a format for agents.**

## Slide 12 — Three file types for agents

- **Eyebrow:** What agents need in the folder
- **Title:** Three types of files.
- **Layout:** 3 numbered cards with icons
  - **01 · Instructions — `CLAUDE.md`** — The rules of the folder. Agents read this first: how it's organized, what's where, how they should behave.
  - **02 · Context — `context/*.md`** — Your information. Reports, memos, briefs, rules, real examples. The knowledge that feeds the AI.
  - **03 · Skills — `skills/*.md`** — Saved prompts for recurring workflows. E.g., take a market report and produce a memo + slide deck + LinkedIn post in one shot.
- **Payoff:** Agents read the instructions, pull the right context, **execute the requested skill.**

## Slide 13 — Skills deep dive

- **Eyebrow:** Deep dive · skills
- **Title:** Repeated prompts for *recurring workflows*. (gradient on "recurring workflows")
- **Layout:** 2 columns
  - **Skill list (left)** — mix of thematic (strategy/finance) and general-purpose, first one featured:
    - market-report-distill (featured) — *thematic*
    - competitor-positioning-brief — *thematic*
    - financial-model-sanity-check — *thematic*
    - meeting-notes-to-actions — *general-purpose*
    - email-thread-summarize — *general-purpose*
    - weekly-status-from-logs — *general-purpose*
  - **Open example (right) · Strategy analyst workflow · skill `market-report-distill`:**
    - Input: Industry market report (PDF) → Outputs: Executive summary (1-pager) · Slide deck (board version) · Internal memo
    - Footer: 1 input · **3 coherent outputs** · zero copy-paste

## Slide 14 — Curating context is the real work

- **Eyebrow:** The whole point
- **Title:** Curating context is the real work.
- **Layout:** 2 side-by-side cards, pink eyebrow
  - **Productivity · Faster.** — Agents do what you would do. With the right context, they accelerate concretely.
  - **Quality · Sharper.** — Output in your tone, on your sources, by your rules. Not generic answers.

## Slide 15 — From search engine to collaborator

- **Eyebrow:** The shift
- **Title:** From search engine to collaborator.
- **Layout:** horizontal 2-step timeline (Before / Now)
  - **Before — Search engine**
    - One question, one answer
    - Forgets everything
    - You repeat the context every time
    - Generic answer
  - **Now — Collaborator that knows you**
    - Knows your work
    - Remembers your rules
    - Starts from your context
    - Precise answer, every time

## Slide 16 — Things to watch out for

- **Eyebrow:** Where to be careful
- **Title:** Things to watch out for.
- **Layout:** 4-card grid, numbered
  - **01 · Errors and hallucinations** — Less frequent with clean context, but always possible. Verify important outputs.
  - **02 · Accountability** — Your name is on it. Agents accelerate; you decide and sign.
  - **03 · Data privacy** — Don't feed sensitive or confidential client data into consumer chatbots.
  - **04 · File modification** — Wrong commands can edit or delete important files. Pay attention.

## Slide 17 — They work with you, not for you

- **Eyebrow:** The right relationship
- **Title:** Agents work *with you*, not in your place. (gradient on "with you")
- **Layout:** 3 cards with icons
  - **Help and accelerate** — They speed up your capabilities. They don't replace your judgment.
  - **Errors propagate** — Without supervision, a small mistake spreads through later chats.
  - **They poison the context** — Errors not caught quickly contaminate the KB itself.
- **Payoff:** Care, supervision, attention: that's your real work.

## Slide 18 — Demo transition cover

- **Eyebrow:** Live Demo · Claude Cowork walkthrough
- **Title (XL white on gradient):** Now let's see it.
- **Subtitle:** A walkthrough through Claude Cowork — one of these agentic tools. Let's open it together.

---

## Notes for reconstruction

- The deck is a **linear narrative**: setup (1–3) → problem (4–6) → conceptual model (7–8) → operational solution (9–13) → meaning of the work (14–17) → demo transition (18). Keep the order.
- The **payoffs** at the bottom of many slides are the point of the slide. Keep them, even if short.
- **Eyebrow** in tracked caps + **large title** + body is the recurring pattern. Replicate it for coherence.
- The **two cover slides** (01 and 18) are the only ones on the pink→purple gradient. Everything else is cream.
- The **recurring footer** (author · brand · slide number) closes every slide.
- Audience: MBA FT 35, international class, finance/strategy/engineering backgrounds. **Not beginners** — keep examples sharp and business-grade.
