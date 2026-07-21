# AI Team Structure

Part of this project's purpose is to demonstrate what it looks like to run a project like a startup where AI agents act as teammates alongside a human founder — including for a founder without a coding background.

## Approach

Rather than designing a full org chart upfront, the plan is to define each AI teammate's role **only once discovery produces a real reason for it** — avoiding speculative process design before there's real scope to react to.

The starting point is **Claude Code subagents**: role definitions the founder interacts with directly through Claude Code, rather than a separate chat app. A future goal (not yet started) is making these teammates reachable via something like Slack or Teams.

## How the human + AI team works together

Three kinds of participant show up in this project, each with a different job:

- **The founder** (human) — owns every decision: product scope, prioritization, what's worth building, and anything risky or externally visible (pushing code, creating tickets, spending money). Nothing that affects the shared GitHub repo or real-world state happens without the founder's say-so.
- **The main Claude Code assistant** — the founder's day-to-day collaborator. Handles direct execution (editing files, running git/GitHub commands, answering questions) and decides when a task calls for a specialist teammate instead of doing it directly.
- **Subagents** (e.g. the `pm` agent) — specialists brought in for a specific kind of work. They produce drafts and recommendations (a requirements doc, a proposed ticket batch, a status report) rather than taking real-world action themselves.

**The working rhythm, in practice:**
1. The founder asks for something in plain language — no special commands or syntax needed.
2. The assistant either does it directly, or recognizes the task fits a specialist role (e.g. "this is a requirements question, bring in the PM agent") and delegates to that subagent.
3. The subagent does focused work and hands back a draft — a document, a proposed plan, a report — for review. It does **not** unilaterally take actions like creating GitHub issues or pushing code.
4. The founder reviews and approves (or redirects) the draft.
5. The assistant carries out any real-world actions that follow — creating the actual tickets, committing and pushing code, updating the wiki — and reports back what was done.

This mirrors a real company's approval chain: specialists recommend, the person accountable for the outcome decides, and execution happens only after that decision. It also means subagents can be given fairly narrow tool access (the PM agent, for instance, has no direct GitHub access — see below) without limiting what actually gets done, since the assistant is the one executing on the founder's behalf.

**Continuity across sessions:** conversations don't run forever, so the project relies on persistent records rather than the assistant "remembering" — `requirements.md`, this wiki, GitHub Issues, and the session logs (`session-log.md`, `build-journal.md`) are the shared source of truth that any future session (or any teammate, human or AI) can pick up from cold.

## Roles stood up so far

### PM agent (`pm`)
The first teammate, and so far the only one with five distinct jobs:
1. **Requirements discovery** — ran the initial interview with the founder before any architecture/tech-stack decisions were made, producing `requirements.md` (see [[Project Vision and Requirements]]). Re-triggered any time the product vision needs revisiting.
2. **Project planning** — turns `requirements.md` into a proposed, sequenced, ticket-ready backlog (the same kind of breakdown that produced the project's first 14 tickets).
3. **Status reporting** — produces founder-friendly progress readouts against the MVP definition and success criteria, given current ticket state and session logs as input.
4. **Backlog prioritization** — recommends what to build next and why, weighing dependencies, MVP-vs-backlog scope, and this project's learning/demo-value success criteria.
5. **Feature spec writing** — writes a focused one-page spec for a single feature (more detail than the whole-product requirements doc) before it gets built, saved under `specs/`.

**Deliberately excluded for now:** user research, competitive/market analysis, metrics/KPI tracking, and go-to-market planning — these need real users, competitors, or a live launch to be genuine work rather than going through the motions on a pre-launch personal project. This was a considered choice, not an oversight, and can be revisited once there's something to research/measure/launch.

**Tool access, by design:** the PM agent has no direct GitHub or shell access — only `AskUserQuestion`, `Read`, `Write`, `Glob`. It drafts plans/reports; the main assistant is responsible for feeding it current ticket state as input and for actually creating/updating GitHub issues afterward. The founder chose this deliberately (favoring a clearer approval step for now) but may grant it direct GitHub access later as the process matures.

### (Next) Architecture/backend agent
Not yet defined. Its job will be turning `requirements.md` into a concrete data model and API design (tracked as [ticket #17](https://github.com/SunandanKadekar/ChordAttack/issues/17)). Per the "don't pre-design the whole team" principle, additional roles (e.g. client-specific agents for web/Android/Windows) will only be defined once there's a concrete reason for them — not in advance.

## How this work is tracked

Organizational work (standing up a new agent role, defining a process) is tracked as GitHub Issues labeled `ai-team`, kept deliberately separate from product-feature tickets (`architecture`/`backend`/`web`/etc.) — see the [Issues tab](https://github.com/SunandanKadekar/ChordAttack/issues). This keeps a visible paper trail of *how the team/company was built*, not just what product features shipped.
