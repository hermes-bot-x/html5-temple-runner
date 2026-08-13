# HTML5 Temple Runner

Endless 3-lane runner inspired by Temple Run, built as a single self-contained
`index.html` using HTML5 canvas and vanilla JavaScript. No dependencies, no CDN,
no external assets — all graphics are drawn procedurally and sound is synthesized
with the Web Audio API.

## Run

Open `index.html` directly in a modern browser, or serve it locally:

```bash
python3 -m http.server 8765
# visit http://localhost:8765
```

No build step, no internet connection required.

## Controls

### Keyboard
- **A / Left arrow**: move one lane left
- **D / Right arrow**: move one lane right
- **W / Up arrow / Space**: jump (also starts / restarts the game)
- **S / Down arrow**: slide (press while airborne to fast-fall)
- **P / Escape**: pause / resume
- **Enter**: start / restart / pause-toggle depending on screen

### Touch / Mouse
- **Swipe left / right**: switch lane
- **Swipe up**: jump
- **Swipe down**: slide
- **Tap**: start / restart on menus, or tap the pause button (top-right) during play

## Gameplay

- Run down an endless three-lane temple trail that gets faster the further you go.
- **Low barriers** (stone logs) — jump over them.
- **High barriers** (vine arches) — slide under them.
- **Full blocks** (large stones) — change lane; they cannot be jumped or slid past.
- **Pits** — jump across the gap.
- Collect glowing gold **coins** for bonus points.
- Your score combines distance travelled and coins collected.
- Your **best score** is saved in `localStorage` and persists between sessions.

## Difficulty

Speed and obstacle frequency scale with distance up to a maximum, while world
generation always guarantees at least one safe lane so runs stay fair.

## Technical notes

- Single mutable game-state object updated by small, mostly-pure functions
  (`clamp`, `lerp`, `project`, `getDifficulty`, `getSpeed`, `checkObstacles`, …).
- Side effects (DOM, canvas rendering, Web Audio, `localStorage`) are isolated
  at the boundaries.
- High-DPI aware: the canvas is sized to `devicePixelRatio` and rendered in CSS
  logical pixels.
- Fully responsive and mobile friendly (`touch-action: none`, large tappable UI,
  on-screen pause button).
- Audio is created lazily after the first user gesture and fails silently if the
  browser blocks it.

## Files

- `index.html` — the complete game (markup, CSS, JavaScript).
- `README.md` — this file.
- `PLAN.md` — implementation plan and acceptance checklist.
