---
title: "Cube Crush: Web puzzle game, built solo"
excerpt: "Can I take an idea all the way to working software people can use, not just a mockup?"
collection: portfolio
order: 6
permalink: /projects/cube-crush/
---

## The problem

Designers often hand off mockups and never see how their decisions hold up in working code, so I wanted to test whether I could take a browser game from idea to a product people can play.

## What made it hard

- **I was the only person on it.** Design, interaction and code were all mine.
- **Games show every flaw.** A late or unclear response to an input is felt right away.
- **Online rankings invite cheating.** A public leaderboard is only useful if scores can't simply be made up.

## What I did to understand it

I built it in stages and checked my work with automated tests: tests for scoring and validation, and browser tests on desktop and mobile layouts. I have not run formal playtests with users.

## Key decisions and why

1. **I chose to build it myself over handing off a design**, because I wanted to learn what my design decisions cost in code.
2. **I chose anonymous players over account sign-up**, because the game should be easy to pick up and play. Players get an identity automatically, with no form to fill in.
3. **I chose to have the server check every score over trusting the number the browser sends**, because a leaderboard where anyone can post any score stops meaning anything.

## Outcome

Cube Crush is live at [cubecrush.vercel.app](https://cubecrush.vercel.app). Players roll a cube, crush parasites, earn cosmetic coins and compete on all-time leaderboards. It shows I can build and ship working software, which I'll need when building prototypes for research studies.

## What I'd study next

- How quickly do new players learn the controls of a browser game without a tutorial, and which feedback cues help most?

---

**Role:** Founder & developer, 2026 · **Built with:** Next.js, React, TypeScript, Three.js, Redis · [Play it live](https://cubecrush.vercel.app)
