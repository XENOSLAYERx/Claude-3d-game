# HOLLOW ASCENT

A single-file 3D third-person arena roguelite that runs in the browser. Open `index.html` — that's the whole game.

You are a **Veilbreaker**: a human who survived contact with the Hollow and came back holding a piece of it. Pick a Sigil, drop into a collapsing octagonal arena, and see how deep you get before the Hollow takes it back.

```
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
```

No build step, no install, no server required. It needs an internet connection on first load for the Three.js CDN script, and nothing else.

---

## Controls

| Input | Action |
|---|---|
| `WASD` | Move (camera-relative) |
| `Mouse` | Orbit camera / aim |
| `LMB` | Basic attack (hold to auto-repeat) |
| `RMB` | Sigil Skill |
| `Shift` | Dash — i-frames, cancels attack recovery |
| `Space` | Jump (double jump via the Skybound card) |
| `Q` | Ultimate |
| `E` | Spend slow-motion (only with Time Fracture) |
| `1` `2` `3` | Pick a card without the mouse |
| `Esc` | Pause and release the pointer lock |

The first click after loading (or after Esc) grabs the pointer lock rather than swinging — that click is the "focus the game" click.

---

## The Sigils

| | RIFT | EMBER | GALE |
|---|---|---|---|
| **HP** | 80 | 130 | 100 |
| **Dashes** | 2 | 2 | 3 |
| **Basic** | Hitscan lance, 18 dmg, pierces 1 | 60° flame cone, 26 dmg + burn | 3-hit chain, 20/20/38, lunges you forward |
| **Skill** | *Fracture* — orb drags enemies in, then detonates for 90 | *Cinderleap* — leap-slam for 70, ignites the ground | *Cross-Cut* — mark 4 enemies, detonate for 55 each |
| **Ultimate** | *Sever* — 3s beam, 140 dmg/s, pierces everything | *Pyre Crown* — 8s aura, 45 dmg/s, kills heal you | *Thousand Veils* — 5s of invulnerable teleport strikes |

The Ultimate meter only fills from aggression: **1 point per damage dealt, 3 per damage taken**, full at 1200. It never ticks up on its own.

## Veilstep

Dash through an attack as it lands and you get **Veilstep**: the world drops to 0.3x for 0.4s, one dash charge is refunded, and you deal +50% damage for 2 seconds. Wave 2's Lungers telegraph hard specifically so you learn this.

## Enemies

**Wisp** (22 HP, swarm) · **Lunger** (48 HP, telegraphs then dashes — the dodge tutor) · **Spitter** (36 HP, leads its shots from 14u) · **Warden** (240 HP elite, frontal shield blocks 90% — flank it) · **Hollow Sovereign** (1800 HP boss every 5th wave, +60% HP each time, three phases; in phase 3 the floor starts falling into the void).

At most **4 enemies may commit to a melee attack at once** — the rest orbit and wait. Being swarmed should be a threat, never a lock.

## The Draft

Kills drop Essence. Every level-up pauses the world and offers 3 of **30 cards** across three rarities (Legendaries unlock at level 8), and they stack multiplicatively — Echo Strike, Cascade, Severance, Twin Sigil, Hollow Bloom, Time Fracture, Glass Storm, and friends. Between waves there's an 8-second breather and an **Altar** offering a choice of 2 boons.

Kills within 3s of each other build a **combo multiplier**: +3% damage per stack, up to 50.

---

## Technical notes

Everything is in one file with no external assets of any kind.

- **Three.js r128** from CDN. No `OrbitControls` (the orbit camera is hand-written), no `CapsuleGeometry` (capsules are built from a `LatheGeometry` profile — r128 predates it).
- **No `localStorage` / `sessionStorage`.** The session best lives in memory only.
- All geometry is procedural, all textures are generated at runtime with `CanvasTexture`, and all audio is synthesized with the Web Audio API — oscillators, a noise buffer, and biquad filters. The music is a scheduled arpeggio that gains a layer every couple of waves.
- **Fixed 60 Hz logic timestep** with an accumulator; rendering interpolates between steps.
- **Pooled everything**: 250 projectiles, 500 particles (one `Points` draw call with a custom shader), 160 Essence motes, 60 damage numbers (DOM, projected), and a per-type FX mesh pool. No allocation in the hot loop — hot paths reuse module-level scratch `Vector3`s.
- Wisps render through a pair of `InstancedMesh`es with per-instance colour for hit flashes.
- `devicePixelRatio` is capped at 2.

Measured headless with 46 live enemies: **0.22 ms per logic step** (the 60 Hz budget is 16.6 ms) and **19–22 draw calls** for the whole scene.

### Poking at it

The game exposes a debug handle on `window` for console tinkering:

```js
HOLLOW.startWave(15)      // jump straight to a boss wave
HOLLOW.takeCard(HOLLOW.cardById.sever)
HOLLOW.S.dmg *= 10
HOLLOW.spawnEnemy('warden', 10, 10)
```
