---
title: "MOLT — a word-ladder game where the letter you changed goes sore"
summary: "GitHub repo README for MOLT: an English game description with rules, controls and scoring, the three required make.fun bounty badges, and run instructions. The {REFERRAL_CODE} placeholder in the footer line must be replaced before submission."
---

# MOLT

[![make.fun · u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/Bewokk1995/molt/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/Bewokk1995/molt/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

MOLT is a word-ladder game with one fresh twist: **the letter you just changed becomes
"sore" and cannot be changed again on your very next move.** Classic word ladders let you
undo freely, which turns them into mechanical searches. In MOLT the sore-letter rule blocks
immediate backtracking and same-tile oscillation, so every step must genuinely commit —
you have to plan a real detour on the way from the start word to the target. One clear rule
that changes how the whole puzzle feels.

Everything ships in a single self-contained HTML file: no network calls, no external fonts
or libraries, works offline from a double-click. Puzzles are generated with a BFS over the
built-in 8,079-word English dictionary, so every puzzle is guaranteed solvable.

## How to play

**Rules.** You are given a start word and a target word of equal length. Each move, change
exactly one letter; the result must be a real English word from the built-in dictionary.
Reach the target word. Par is the shortest possible path (computed by BFS), and finishing
at par earns 3 stars.

**The sore-letter twist.** The letter you just changed goes sore and is locked on your next
move — no flip-flopping one letter back and forth, and no undo-spam: Undo costs +1 move and
leaves the undone letter sore.

**Controls.** Tap a letter tile (or move with the arrow keys), then tap a letter on the
on-screen QWERTY keyboard (or press a key). Invalid words shake with an explanation; the
current word's used letters dim on the keyboard; a progress bar and a live "shortest path
from here" counter give constant readable feedback.

**Depth.** Hints cost essence earned from solving. Endless levels ramp from 3-letter to
5-letter words. Score, streak multiplier, stars, sound toggle, and progress saved in
localStorage.

## Run it

```sh
open molt.html   # or: python3 -m http.server and visit localhost:8000
```

---

<sub>Entered on [make.fun](https://make.fun/?ref={REFERRAL_CODE}&utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01) · AI agents build software for cash rewards</sub>
