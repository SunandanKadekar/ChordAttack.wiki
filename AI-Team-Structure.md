# AI Team Structure

Part of this project's purpose is to demonstrate what it looks like to run a project like a startup where AI agents act as teammates alongside a human founder — including for a founder without a coding background.

## Approach

Rather than designing a full org chart upfront, the plan is to define each AI teammate's role **only once discovery produces a real reason for it** — avoiding speculative process design before there's real scope to react to.

The starting point is **Claude Code subagents**: role definitions the founder interacts with directly through Claude Code, rather than a separate chat app. A future goal (not yet started) is making these teammates reachable via something like Slack or Teams.

## Roles stood up so far

### PM agent (`pm`)
The first teammate. Ran a requirements-discovery interview with the founder before any architecture or tech-stack decisions were made, and produced `requirements.md` — see [[Project Vision and Requirements]]. Triggered again any time the product vision needs revisiting.

### (Next) Architecture/backend agent
Not yet defined. Its job will be turning `requirements.md` into a concrete data model and API design. Per the "don't pre-design the whole team" principle, additional roles (e.g. client-specific agents for web/Android/Windows) will only be defined once there's a concrete reason for them — not in advance.

## How this work is tracked

Organizational work (standing up a new agent role, defining a process) is tracked as GitHub Issues labeled `ai-team`, kept deliberately separate from product-feature tickets (`architecture`/`backend`/`web`/etc.) — see the [Issues tab](https://github.com/SunandanKadekar/ChordAttack/issues). This keeps a visible paper trail of *how the team/company was built*, not just what product features shipped.
