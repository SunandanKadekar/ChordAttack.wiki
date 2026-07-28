# Team & Processes

A quick-reference page for anyone joining ChordAttack — human or AI. If you're new here, this page
tells you who's on the team and what standing practices already exist, so you don't have to
rediscover them from scratch. For the full reasoning behind *why* the team is structured this way,
see [[AI Team Structure]] — this page is the short version, kept current as the team and its
practices grow.

## Org chart

```mermaid
graph TD
    Founder["Founder<br/>Sunandan Kadekar"] --> Assistant["Main Assistant<br/>Claude Code"]
    Assistant --> PM["PM Agent<br/>pm subagent"]
    Assistant --> Architect["Architect Agent<br/>architect subagent"]
```

This isn't a traditional management hierarchy — it's an accountability chain. The founder owns
every decision and approves all work before it ships. The main assistant is the default executor
and the one that routes work to a specialist when a task calls for one. The PM agent and the
architect agent are specialists: brought in for their respective kinds of work, reporting back
through the assistant for the founder's review.

## Roles

| Role | Who / what | In one line |
|---|---|---|
| **Founder** | Sunandan Kadekar | Owns every decision — scope, priorities, anything external or risky. Approves all work. |
| **Main Assistant** | Claude Code | Day-to-day collaborator — executes directly, or delegates to a specialist and carries out whatever gets approved. |
| **PM Agent** | `pm` subagent (`.claude/agents/pm.md`) | Requirements discovery, project planning, status reporting, backlog prioritization, feature specs, and keeping this page current. Drafts for approval; has narrow, attributable GitHub and wiki write access of its own. |
| **Architect Agent** | `architect` subagent (`.claude/agents/architect.md`) | Owns backend system design — data model, API contract, tech stack, database choice, and Azure hosting shape — grounded in `requirements.md`. Produces `architecture.md` for review, and has its own narrowly scoped GitHub bot identity (`architect-agent-chordattack`) that can commit only that file, on its own branch, and open a PR back to `main` — it cannot merge and cannot touch any other file. No GitHub issue or wiki access; hands those off to the founder or PM agent. |

## Processes

Standing practices already in place. This list should grow every time a new one gets established —
treat it as living documentation, not a one-time writeup.

| Process | What it does | Where it's defined |
|---|---|---|
| **Requirements before architecture** | The full product vision and requirements — including future features — get captured before any architecture or tech-stack decision locks in. | `CLAUDE.md`, `requirements.md` |
| **End-of-session logging** | After each work session, four things happen: a progress log, build documentation, and a prompt/question review get appended to `session-log.md`, `build-journal.md`, and `prompt-reviews.md`; and the founder briefing Claude Artifact deck gets refreshed (updated ticket/status counts, a new track for any major decision or org change made that session, and an updated "Last updated" date on the cover) by fetching its current content and republishing to the same URL. The deck refresh is a no-op if nothing that session changed what the deck shows. The wiki gets updated too, if anything session-worthy changed. | `CLAUDE.md`, `.claude/skills/end-session/SKILL.md` |
| **Ticket tracking** | All work — product and organizational — is tracked as GitHub Issues. Labels distinguish product area (`architecture`/`backend`/`web`/etc.), organizational work (`ai-team`), unscheduled work (`future`), and progress (`status:new`/`status:in-progress`/`status:done`). | GitHub Issues |
| **Approval chain** | Subagents produce drafts and recommendations, not real-world actions, by default. The founder reviews and approves. The assistant (or an agent explicitly authorized for one narrow action) carries out what's approved. | [[AI Team Structure]] |
| **PM agent's own GitHub identity** | Issue creation, edits, labels, and comments are performed by the PM agent's own bot account (`pm-agent-chordattack`), never the founder's or assistant's personal GitHub login — so ticket actions stay individually attributable. | [[AI Team Structure]], `scripts/pm-agent-gh.sh` |
| **Weekly status report** | Every Friday, an automated cloud routine generates a founder-facing status report — covering both team-building and product-building progress — and drafts it as a Gmail email for the founder to review and send. | claude.ai/code/routines (account-level, not git-backed — see [[AI Team Structure]]) |
| **Team & process documentation upkeep** | Whenever a new team process is established, or an existing one changes, this page gets reviewed and updated (org chart, roles, and/or processes table) automatically, without needing to be asked — the PM agent does the review and commits the edit under its own bot identity. If nothing actually changed, it's a no-op rather than a forced edit. | `.claude/skills/update-team-processes/SKILL.md`, `.claude/agents/pm.md` (Job 6), `scripts/pm-agent-wiki.sh` |
| **Backend design ownership** | Backend system design decisions — data model, API contract, tech stack, database, and Azure hosting shape — are owned by the architect agent and grounded in `requirements.md`, rather than decided ad hoc while building. Output goes to `architecture.md` for founder review before backend build work starts. | `.claude/agents/architect.md`, `architecture.md` |
| **Architecture doc versioning (PR-based)** | Changes to `architecture.md` are proposed, not applied directly: the architect agent's own scoped bot identity (`architect-agent-chordattack`) creates a branch, commits only that one file, pushes, and opens a PR back to `main`. It cannot merge — the founder reviews and merges (or closes) the PR manually. This is the only file that identity can touch; it still has no access to issues or the wiki. Verified end-to-end via smoke-test PR #18. | `scripts/architect-agent-git.sh`, `.claude/agents/architect.md` |
