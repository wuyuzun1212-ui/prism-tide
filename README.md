# Prism Tide

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/wuyuzun1212-ui/prism-tide/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/wuyuzun1212-ui/prism-tide/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)


A single-file maze game. Gather the three tide-shards hidden in a procedurally
generated maze, then escape through the portal in the far corner — against the
clock, and against your own best run.

## How to play

1. Open `game/index.html` in any modern desktop or mobile browser. No server,
   no build step, no internet connection needed.
2. Press **Start** (or Enter). The clock starts on your first step.
3. Collect all **three ◆ tide-shards**. The portal stays sealed until you have
   every one of them.
4. Reach the **glowing portal** in the far corner to finish the run.
5. Dodge the **tide sentries** patrolling the maze — they chase when you get
   close, and being caught drags you back to the start.
   Pearls tucked into dead ends are worth bonus score.
6. **Tide gates** — a handful of shortcut passages open and shut on a fixed
   tide cycle (watch the countdown above the board; gates blink before they
   turn). Wait for a shortcut, detour around a shut gate, or slip through and
   leave a sentry stranded on the wrong side. The base maze never closes, so
   a gate can reroute you but never trap you.

Your exploration chart (top right) fills in as you move, sentries are always
charted as pink pips, and the maze around you lights up where you have been.
At the end of a run you get your time, your step count, the length of the
optimal route through that maze, a score, stars, and a rank from S to D based
on how close your route was to optimal. There is also a **Daily maze** — the
same seed for everyone, every day.

## Controls

| Input | Action |
| --- | --- |
| Arrow keys / `W` `A` `S` `D` | Move |
| Mouse click on a charted cell | Walk there along explored ground |
| Swipe / on-screen pad | Move (touch devices) |
| `P` or `Esc` | Pause / resume |
| `R` | Restart the same maze |
| `N` | Generate a new maze |

## Difficulties

- **Drift** — 15 × 11, a gentle warm-up.
- **Surge** — 21 × 15, the standard run.
- **Abyss** — 27 × 19, for people who enjoy being lost.

Best times per difficulty are kept in your browser's local storage.

## How it works

- Every maze is generated from a seed with a recursive-backtracker algorithm,
  then lightly "braided" (a few extra walls removed) so routes involve real
  choices instead of one forced path. The seed is shown in the header.
- Shards are placed with a max-min spread so they pull you across the whole
  maze rather than clustering in one corner.
- The optimal route is computed exactly with breadth-first search over every
  shard order, which is what your rank is measured against.
- Art is drawn on `<canvas>` and sound is generated with WebAudio — there are
  no image or audio assets, and the game makes no network requests.

## Screenshots

| Mid-run — sentries and tide gates | Exploring — chart filling in | Portal open | Run complete |
| --- | --- | --- | --- |
| ![Mid-run](screenshots/01-start.jpg) | ![Exploring](screenshots/02-exploring.jpg) | ![Portal open](screenshots/03-portal-open.jpg) | ![Run complete](screenshots/04-win.jpg) |

## License

MIT — see [LICENSE](LICENSE).
