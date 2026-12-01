---
title: "Cube Crush: Web puzzle game, built solo"
excerpt: "People looking to pass a few minutes needed a fun, simple game they could start right away in a browser, with no downloads or sign-ups."
collection: portfolio
order: 5
permalink: /projects/cube-crush/
---

## The problem

People looking for a quick way to pass a few minutes need a game they can start right away and enjoy in short sessions, without downloads, sign-ups or long tutorials, so I set out to build a fun, simple browser game that anyone can pick up and play.

## What made it hard

- **I was the only person on it.** Design, interaction and code were all mine.
- **Games show every flaw.** A late or unclear response to an input is felt right away.
- **Online rankings invite cheating.** A public leaderboard is only useful if scores can't simply be made up.

## What I did to understand it

I built it in stages and checked my work with automated tests: tests for scoring and validation, and browser tests on desktop and mobile layouts.

## Key decisions and why

1. **I chose to build it myself over handing off a design**, because I wanted to learn what my design decisions cost in code.
2. **I chose anonymous players over account sign-up**, because the game should be easy to pick up and play. Players get an identity automatically, with no form to fill in.
3. **I chose to have the server check every score over trusting the number the browser sends**, because a leaderboard where anyone can post any score stops meaning anything.

## Outcome

Cube Crush is live at [cubecrush.vercel.app](https://cubecrush.vercel.app). Players roll a cube, crush parasites, earn cosmetic coins and compete on all-time leaderboards. It shows I can build and ship working software.

Building it myself taught me to prototype interactive systems end to end, which I want to use to build study materials and test conditions for user experiments.

## What I'd study next

- How quickly do new players learn the controls of a browser game without a tutorial, and which feedback cues help most?

---

**Role:** Founder & developer, 2026 · **Built with:** Next.js, React, TypeScript, Three.js, Redis · [Play it live](https://cubecrush.vercel.app)
