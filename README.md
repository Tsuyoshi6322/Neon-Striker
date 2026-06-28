# Neon Striker

> A cyberpunk bullet hell built with nothing but a `<canvas>` and vanilla JavaScript.

**[▶ Play instantly](./neon-striker-standalone.html)** — download the file, double-click, done.  
No install. No server. No dependencies.

---

## Gameplay

Pilot your neon ship through escalating waves of enemies. Every fourth wave a two-phase boss
appears — survive long enough and it shifts into a faster, more aggressive form. Your hi-score
persists across sessions via `localStorage`.

### Controls

| Input | Action |
|-------|--------|
| `Arrow keys` or `WASD` | Move |
| — | Auto-fire (always on) |

### Enemy types

| Enemy | Colour | Attack pattern |
|-------|--------|----------------|
| **Drone** | Pink `#ff2d78` | Single aimed shot |
| **Guardian** | Purple `#a855f7` | 3-way spread shot |
| **Phantom** | Gold `#ffd700` | 12-bullet ring burst |
| **Boss — Phase 1** | Purple | 5-way spread |
| **Boss — Phase 2** | Pink | 3-way spread + rotating 3-arm spiral |

Boss phase 2 triggers at 50 % HP — fire rate increases, colour shifts from purple to pink.

### Scoring

| Event | Points |
|-------|--------|
| Hit an enemy | +10 |
| Kill Drone | +50 |
| Kill Guardian | +80 |
| Kill Phantom | +120 |
| Kill Boss | +500 |

---

## Stack

```
HTML5 Canvas 2D API     all rendering — zero image files
Vanilla JavaScript      no frameworks, no build step
requestAnimationFrame   60 fps game loop
localStorage            hi-score persistence
```

---

## Files

```
neon-striker/
└──  neon-striker-standalone.html   ← single-file build (just open this)
```

> **Why a standalone file?**  
> Browsers block `<script src="...">` when a page is opened via the `file://` protocol.
> `neon-striker-standalone.html` collapses all CSS and JS inline so it runs with a
> double-click — no local server needed.

---

## Architecture

**Shared `Bullet` class** — player and enemy projectiles are the same object, differentiated
only by velocity vector and colour. One class, zero duplication.

**Single-method enemies** — the `Enemy` base class owns the fire timer, HP tracking, and the
default draw call. Subclasses override only `firePattern(state)`. Adding a new enemy type is
about 30 lines.

```js
class Drone extends Enemy {
  constructor(x, y) {
    super(x, y, { hp: 2, color: '#ff2d78', fireRate: 1200 });
  }
  firePattern(state) {
    const angle = angleTo(this, state.player);
    state.eBullets.push(new Bullet(this.x, this.y,
      Math.cos(angle) * 4, Math.sin(angle) * 4, '#ff2d78'));
  }
}
```

**Reactive wave spawner** — `tickWaveSpawner()` watches `state.enemies.length`. A new wave
spawns the frame the last enemy dies — no timers, no gaps between waves.

**Explicit state object** — all mutable data lives in a single `state` object passed explicitly
to every `update()` and `draw()` call. No hidden globals beyond `canvas` and `ctx`.

**Frame-rate independent** — fire timers use `performance.now()` in milliseconds, not frame
counts. Behaviour is identical at 30 fps and 144 fps.

**Nine render layers** — draw order is explicit and fixed:

```
1  clearRect          — wipe previous frame
2  bg.draw()          — parallax grid (bottom of stack)
3  particles          — explosions behind game objects
4  powerups           — collectible drops
5  eBullets           — enemy projectiles (behind enemies)
6  enemies            — enemy sprites
7  bullets            — player projectiles
8  player             — ship (above everything except UI)
9  drawHUD()          — score / lives / boss bar (always on top)
```

**`ctx.save()` / `ctx.restore()` discipline** — every draw call wraps its `shadowBlur` /
`shadowColor` / `globalAlpha` settings in a save/restore pair to prevent glow state bleeding
into the next layer.

---

## Colour palette

| Token | Hex | Used for |
|-------|-----|----------|
| Cyan | `#00e5ff` | Player, player bullets, UI glow |
| Neon Pink | `#ff2d78` | Drone, boss phase 2 |
| Purple | `#a855f7` | Guardian, boss phase 1 |
| Gold | `#ffd700` | Phantom, HUD hi-score |
| Acid Green | `#39ff14` | Power-ups, particles |
| Void | `#06060f` | Background fill |

---

## Docs included

| File | Contents |
|------|----------|
| `neon-striker-tutorial.html` | Interactive 5-module build guide — copyable code for every system, with callouts and a step-by-step walkthrough |
| `neon-striker-graphics.html` | Live sprite reference — every visual element rendered in-browser alongside the canvas code that draws it; includes HUD preview, draw-order diagram, and glow technique demo |
| `DEVLOG.md` | Architecture decisions, time log, LLM vs manual split, debugging notes |

---

## Possible extensions

- Power-up drops (spread shot, rapid fire, shield)
- Sound effects via Web Audio API
- Screen shake on hit / boss death
- Enemy movement patterns (swooping Drones, orbiting Phantoms)
- Mobile touch controls
- Leaderboard via a small backend or Firebase

---

## License

MIT — do whatever you like with it.