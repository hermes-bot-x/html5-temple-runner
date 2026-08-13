# Temple Runner Implementation Plan

## Goal

Build a polished Temple Run-style endless 3-lane runner as a single self-contained `index.html` using HTML5 canvas and vanilla JavaScript only. No dependencies, CDN, or external assets. Update `README.md` after implementation.

## File Scope

- `index.html`: Complete game, styles, canvas, JavaScript, procedural drawing, WebAudio.
- `README.md`: Run instructions, controls, gameplay summary.
- `PLAN.md`: This implementation plan.

## Architecture

Use a small functional core with one mutable game state object updated by pure or mostly pure functions.

Primary modules inside the single script:

- Constants/config:
  - Lane count, lane width, player dimensions, gravity, jump velocity, slide duration.
  - Spawn distances, obstacle dimensions, coin values, speed/difficulty limits.
  - Game modes: `start`, `playing`, `paused`, `gameOver`.

- State creation:
  - `createInitialState(bestScore)`
  - `resetRun(state)`

- Game loop:
  - `requestAnimationFrame(loop)`
  - Fixed-ish delta clamp to avoid huge jumps after tab switching.
  - `update(state, input, dt)`
  - `render(ctx, state)`

- Input:
  - Keyboard state and action queue.
  - Touch gesture recognizer converting swipes/taps into actions.
  - High-level actions: `left`, `right`, `jump`, `slide`, `pause`, `start`, `restart`.

- World generation:
  - Procedural segment spawning ahead of player.
  - Obstacles, coins, pits generated per lane.
  - Despawn entities behind camera.

- Collision:
  - Lane-aligned collision checks with Z/depth ranges.
  - Player vertical/slide state determines whether specific hazards are avoided.

- Rendering:
  - Procedural canvas layers with perspective scaling.
  - No image assets.

- Audio:
  - Lazy-created WebAudio context after first user gesture.
  - Short beeps for coin, jump, crash, start/restart.

## State Shape

Use a single object like:

```js
{
  mode: "start",
  time: 0,
  distance: 0,
  score: 0,
  bestScore: 0,
  speed: 16,
  difficulty: 0,

  player: {
    lane: 1,
    targetLane: 1,
    xLerp: 1,
    y: 0,
    vy: 0,
    grounded: true,
    sliding: false,
    slideTime: 0,
    invulnerableTime: 0
  },

  world: {
    cameraZ: 0,
    nextSpawnZ: 30,
    obstacles: [],
    coins: [],
    particles: []
  },

  input: {
    actions: []
  },

  ui: {
    flash: 0,
    shake: 0
  }
}
```

Keep generated entities as plain objects:

```js
{
  id,
  type: "low" | "high" | "block" | "pit",
  lane,
  z,
  length,
  collected: false
}
```

Coins:

```js
{
  id,
  lane,
  z,
  y,
  value,
  collected: false
}
```

## Game Loop

1. Initialize canvas and state.
2. Start `requestAnimationFrame`.
3. On each frame:
   - Calculate `dt` in seconds.
   - Clamp `dt` to about `0.033`.
   - Process queued input actions.
   - If mode is `playing`, update simulation.
   - Always render current mode.
4. Avoid multiple loops on restart; reset state only.

Update order:

1. Apply input actions.
2. Update difficulty and speed.
3. Advance distance/camera.
4. Update player vertical physics and slide timer.
5. Spawn world content ahead.
6. Remove old content behind player.
7. Check coin collection.
8. Check obstacle/pit collisions.
9. Update score and best score.
10. Update particles/screen shake/UI timers.

## Controls Mapping

Keyboard:

- `ArrowLeft`, `A`: lane left.
- `ArrowRight`, `D`: lane right.
- `ArrowUp`, `W`, `Space`: jump.
- `ArrowDown`, `S`: slide.
- `P`, `Escape`: pause/resume.
- `Enter`, `Space`: start/restart when on start or game over screen.

Touch:

- Swipe left: lane left.
- Swipe right: lane right.
- Swipe up: jump.
- Swipe down: slide.
- Tap on start/game over: start/restart.
- Tap pause button area: pause/resume.

Input rules:

- Clamp lane between `0` and `2`.
- Jump only when grounded.
- Slide only when grounded and not already sliding.
- Pause only during `playing` or `paused`.
- Ignore movement actions on start/game over except start/restart keys.

## Movement

Player lane changes are discrete logically but rendered smoothly:

- `player.lane` changes instantly for collision.
- `player.xLerp` interpolates toward `player.lane` for visuals.
- This keeps controls responsive while preserving polished motion.

Jump:

- On jump: `vy = jumpVelocity`, `grounded = false`.
- Apply gravity each update.
- Clamp `y >= 0`.
- When landing: `y = 0`, `vy = 0`, `grounded = true`.

Slide:

- Set `sliding = true`, `slideTime = slideDuration`.
- Reduce visual player height during render.
- Collision treats high barriers as safe only while sliding.
- Cancel slide when timer ends.

## Obstacles

Types:

- Low barrier:
  - Must jump.
  - Collision if same lane, overlapping Z, and player is not high enough.

- High barrier:
  - Must slide.
  - Collision if same lane, overlapping Z, and player is not sliding.

- Full block:
  - Must change lane.
  - Collision if same lane and overlapping Z regardless of jump/slide.

- Pit/gap:
  - Must jump.
  - Collision if same lane, overlapping Z, and player is grounded or too low.

Collision design:

- Player occupies a short Z range around camera/player position.
- Entity collision triggers when `entity.z - cameraZ` is within a near range, for example `0.5` to `2.2`.
- Use forgiving thresholds for mobile play.
- Pit uses longer `length`.
- Low barriers and pits require `player.y > safeJumpHeight`.
- High barriers require `player.sliding === true`.

## Coins And Score

Score components:

- Distance score increases continuously: `distance * distanceMultiplier`.
- Coins add fixed points, for example `+25`.
- HUD shows:
  - Current score.
  - Coins collected.
  - Distance.
  - Best score.

Coin collection:

- Same lane.
- Z overlap near player.
- Coin collected if not already collected.
- Mark collected and spawn small particle/spark.
- Play coin beep.

Best score:

- Load from `localStorage.getItem("templeRunnerBestScore")`.
- Save on game over if current score exceeds best.
- Guard localStorage with `try/catch` for private/incognito browser edge cases.

## Difficulty Curve

Difficulty increases based on distance/time:

```js
difficulty = Math.min(1, distance / 2500)
speed = baseSpeed + difficulty * speedRange
```

Spawn changes over time:

- Start:
  - More coins.
  - Single obstacles.
  - Longer gaps between hazards.

- Mid game:
  - More frequent obstacles.
  - Occasional two-lane blocked patterns with one safe lane.
  - More pits.

- Late game:
  - Faster speed.
  - Shorter spawn spacing.
  - Mixed obstacle sequences.
  - Avoid impossible patterns.

Rules to keep generation fair:

- Always leave at least one safe lane for full-block rows.
- Do not spawn an unavoidable low/high/pit sequence too close together.
- Avoid placing a slide obstacle immediately after a pit unless enough distance exists.
- Keep a minimum reaction distance based on current speed.
- Spawn coins in safe lanes or in jump arcs where reasonable.

## World Generation

Generate content by Z position ahead of camera:

- Maintain `world.nextSpawnZ`.
- While `nextSpawnZ < cameraZ + spawnAheadDistance`, spawn a segment.
- Segment chooses one of:
  - Coin line.
  - Single obstacle.
  - Two-lane obstacle row.
  - Pit.
  - Mixed coin + obstacle pattern.
- Advance `nextSpawnZ` by a spacing value that shrinks with difficulty.

Candidate helper functions:

- `randomChoice(items, rng)`
- `chooseSafeLane(rng)`
- `makeObstacle(type, lane, z)`
- `makeCoinLine(lane, z, count, spacing)`
- `spawnSegment(state, rng)`

Use `Math.random()` for scope simplicity unless a tiny seeded RNG is equally quick.

## Rendering Layers

Canvas should be responsive and high-DPI aware:

- CSS fills viewport.
- JS sizes canvas to `clientWidth * devicePixelRatio`.
- Render in CSS logical dimensions via `ctx.setTransform(dpr, 0, 0, dpr, 0, 0)`.

Layers:

1. Background:
   - Sky gradient.
   - Jungle/temple silhouettes.
   - Distant mountains/trees.

2. Track:
   - Perspective road/trail trapezoid.
   - Three lane strips.
   - Moving floor markers based on `cameraZ`.
   - Side walls/ruins/torches for speed feel.

3. Entities:
   - Render from far to near.
   - Convert world Z/lane to screen position using perspective helper.
   - Draw obstacles procedurally:
     - Low barrier: waist-high stone/log.
     - High barrier: overhead arch/vine.
     - Full block: large stone block.
     - Pit: dark gap with broken edges.
   - Draw coins as rotating gold ellipses.

4. Player:
   - Center-bottom runner figure.
   - Lane interpolated.
   - Squash/stretch on jump/slide.
   - Simple shadow.

5. Particles/effects:
   - Coin sparkles.
   - Crash flash.
   - Screen shake.

6. UI:
   - HUD top area.
   - Pause button hint.
   - Start overlay.
   - Pause overlay.
   - Game over overlay.

Perspective helper:

```js
function project(lane, zOffset, y) {
  const depth = clamp(zOffset / visibleDistance, 0, 1)
  const scale = lerp(1.4, 0.18, depth)
  const centerX = width / 2
  const roadHalfWidth = lerp(width * 0.42, width * 0.08, depth)
  const laneX = centerX + ((lane - 1) / 1) * roadHalfWidth * 0.62
  const screenY = lerp(height * 0.82, height * 0.28, depth) - y * scale
  return { x: laneX, y: screenY, scale }
}
```

## UI Screens

Start screen:

- Title.
- Short controls summary.
- “Press Enter / Tap to Start”.
- Best score display.

HUD:

- Score.
- Coins.
- Distance.
- Best.
- Pause hint.

Pause:

- Dim overlay.
- “Paused”.
- Resume instructions.

Game over:

- Final score.
- Coins/distance.
- Best score/new best indicator.
- Restart instructions.

## Audio

Optional but implement if time permits because it adds polish.

Audio constraints:

- Create `AudioContext` only after user gesture.
- Use oscillator + gain envelope.
- No external files.

Sounds:

- Jump: short upward beep.
- Coin: bright ping.
- Crash: low buzz.
- Start/restart: short confirmation chirp.

Helpers:

- `ensureAudio()`
- `playBeep({ frequency, duration, type, volume })`
- `playCoinSound()`
- `playCrashSound()`

## Responsive And Mobile

- Canvas full viewport.
- Prevent browser scrolling/zoom gestures on canvas via CSS `touch-action: none`.
- Use safe-area padding for HUD if needed.
- Large readable HUD text.
- Tap/swipe gestures should work one-handed.
- Pause accessible through keyboard and touch.

## Functional Composition Guidelines

Prefer plain data and small functions:

- Pure-ish functions:
  - `clamp`, `lerp`, `project`, `getDifficulty`, `getSpeed`.
  - `nextPlayerAfterAction(player, action)`.
  - `collides(player, entity, cameraZ)`.
  - `scoreFromDistance(distance)`.

- Isolate side effects:
  - DOM setup.
  - Event listeners.
  - Canvas rendering.
  - WebAudio.
  - localStorage.

- Avoid classes unless a browser API requires object construction.
- Keep mutation localized to the main update loop for performance/readability.

## Implementation Steps

1. Create `index.html` shell:
   - Canvas.
   - Embedded CSS.
   - Embedded JS.
   - Responsive sizing.

2. Add constants, utilities, state creation, localStorage helpers.

3. Add input handling:
   - Keyboard.
   - Touch/swipe.
   - Action queue.

4. Add game loop and modes:
   - Start.
   - Playing.
   - Paused.
   - Game over.
   - Restart.

5. Add player movement:
   - Lane switching.
   - Jump physics.
   - Slide timer.

6. Add world generation:
   - Obstacles.
   - Pits.
   - Coins.
   - Cleanup.

7. Add collision and scoring:
   - Obstacle collision.
   - Coin collection.
   - Distance score.
   - Best score persistence.

8. Add rendering:
   - Background.
   - Track.
   - Entities.
   - Player.
   - HUD and overlays.

9. Add polish:
   - Particles.
   - Screen shake.
   - WebAudio beeps.
   - Better colors and procedural temple styling.

10. Update `README.md`:
   - Browser run instructions.
   - Controls.
   - Feature list.

11. Verify manually:
   - Open locally with `python3 -m http.server 8765`.
   - Test keyboard controls.
   - Test touch via browser mobile emulation if available.
   - Test pause/resume.
   - Test restart.
   - Confirm best score persists after reload.

## Acceptance Checklist

- `index.html` runs with no external network requests.
- Game uses HTML5 canvas and vanilla JS only.
- Three lanes are visible and functional.
- Player can move left/right, jump, and slide.
- Low barriers require jumping.
- High barriers require sliding.
- Full blocks require lane change.
- Pits require jumping.
- Coins can be collected and increase score.
- Distance contributes to score.
- Best score persists in localStorage.
- Difficulty increases over time.
- Start screen exists.
- HUD exists during play.
- Pause/resume works.
- Game over screen exists.
- Restart works without page reload.
- Keyboard controls work.
- Touch/swipe controls work.
- Canvas is responsive on desktop and mobile sizes.
- Procedural graphics are polished enough to communicate a temple runner theme.
- WebAudio beeps work after user interaction or fail gracefully.
- README is updated.
