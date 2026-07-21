# Project Vision and Requirements

This page summarizes the product vision. The full detail lives in `requirements.md` in the main repo — this page is a portfolio-friendly narrative version of it.

## Purpose

This is a **portfolio/demo project first, real-world usage second**. The goal is to demonstrate the ability to take an idea from concept to a fully shipped, real-world-style product — real backend, multiple clients, cloud hosting — and to document that journey. Every major decision favors making the *build story* clear and explainable over optimizing for scale that a personal project doesn't need.

## What the app does

Captures guitar chords and how to play each one: chord name, root note and type (major, minor, 7th, sus2, sus4, diminished, augmented, maj7, min7 in v1), and one or more playable finger-position shapes per chord (e.g. an open-position version and an alternate up the neck).

## Platforms

All three ship eventually: **web, Android, and Windows desktop** — all calling one shared backend API, hosted on Azure. **Web ships first**, since it's fastest to build and easiest to demo; Android and Windows follow once the backend is proven out.

## v1 (MVP) scope

- Browse and search the chord library
- View chord diagrams, including multiple shapes per chord
- User accounts with saved/favorite chords
- Accessibility and performance treated as explicit, demonstrable qualities — not an afterthought

## Deferred to later (already planned, not yet built)

- **Audio playback** of chord sounds
- **Mood/scale-based chord progression generator** — pick a mood (happy, dark, sad) or a scale (major, minor), and the app generates a fitting progression using music-theory logic (not just a fixed list of song progressions)
- **Practice/quiz mode**
- **Capo position support**
- Android and Windows clients (once web + backend are proven)

## Open questions (intentionally unresolved, not overlooked)

- Whether/when offline viewing becomes a real requirement
- Build order between the progression generator and quiz mode
- Azure budget ceiling (currently no number — leaning cheap/free-tier by default)
- Concrete accessibility/performance targets (the intent is locked, specific measurable bars aren't)

## Success criteria for v1

1. Works end-to-end across all three platforms
2. The builder can explain *why* every major decision was made, not just what was built
3. Polished enough to show in a portfolio/interview setting
