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
| `F` | Second Skill (only with Sigil Fracture) |
| `E` | Spend slow-motion (only with Time Fracture) |
| `1`–`6` | Pick a card without the mouse |
| `Esc` | Pause and release the pointer lock |

The first click after loading (or after Esc) grabs the pointer lock rather than swinging — that click is the "focus the game" click.

---

## The six Sigils

| | HP | Dashes | Basic | Skill | Ultimate |
|---|---|---|---|---|---|
| **RIFT** | 115 | 2 | Hitscan lance, 18 dmg, pierces 1 | *Fracture* — orb drags enemies in, detonates for 90 | *Sever* — 3s beam, 140 dmg/s, pierces everything |
| **EMBER** | 180 | 2 | 60° flame cone, 26 dmg + burn | *Cinderleap* — leap-slam for 70, ignites the ground | *Pyre Crown* — 8s aura, 45 dmg/s, kills heal you |
| **GALE** | 140 | 3 | 3-hit chain, 20/20/38, lunges you forward | *Cross-Cut* — mark 4 enemies, detonate for 55 each | *Thousand Veils* — 5s of invulnerable teleport strikes |
| **TEMPEST** | 150 | 2 | Arc bolt, 16 dmg, chains to 2 more at 70% | *Storm Rune* — 3s of strikes on a random enemy in 14u for 30 | *Maelstrom* — 6s storm, 55 dmg/s across 4 targets, +40% speed |
| **UMBRA** | 145 | 2 | Shadow claw, 22 dmg, heals 2 per enemy hit | *Wraith* — two hunting wraiths that detonate for 60 | *Devour* — 7s field, 30 dmg/s, 35% of it heals you |
| **GRAVITON** | 190 | 2 | Crush, 34 dmg where you aim, drags enemies in | *Reversal* — 14u pulse, 40 dmg, hurls back and roots 1.2s | *Event Horizon* — 5s vortex, 40 dmg/s, then a 250 implosion |

The Ultimate meter only fills from aggression: **1 point per damage dealt, 3 per damage taken**, full at 1200. It never ticks up on its own.

## Veilstep

Dash through an attack as it lands and you get **Veilstep**: the world drops to 0.3x for 0.4s, one dash charge is refunded, and you deal +50% damage for 2 seconds. Wave 2's Lungers telegraph hard specifically so you learn this.

## Enemies

**Wisp** (22 HP, swarm) · **Lunger** (48 HP, telegraphs then dashes — the dodge tutor) · **Spitter** (36 HP, leads its shots from 14u) · **Seeker** (18 HP, fast flyer that dives and detonates) · **Brood** (70 HP, splits into three Wisps on death) · **Hexer** (44 HP, drops delayed runes under your feet — punishes standing still) · **Warden** (240 HP elite, frontal shield blocks 90%, so flank it).

From wave 4 onward, any non-Wisp spawn can roll an **elite modifier** — *Armored* (much tougher), *Swift* (much faster), or *Volatile* (explodes on death) — marked by a coloured ring and worth double Essence.

At most **4 enemies may commit to a melee attack at once** — the rest orbit and wait. Being swarmed should be a threat, never a lock.

## Bosses

Every fifth wave, a boss **falls out of the void onto the centre of the arena**. The two alternate, and each has three phases with a screen-clearing shockwave at 66% and 33%:

- **Hollow Sovereign** (1800 HP) — telegraphed ground slams and Wisp summons, then a rotating four-beam sweep, then an enrage where the arena floor starts dropping away.
- **Void Tyrant** (2200 HP) — five orbiting void orbs and spread volleys, then blink-strikes with a telegraphed cone slam, then expanding radial waves you have to jump the gaps of.

Each reappearance is +40% HP.

## The Draft

Kills drop Essence. Every level-up pauses the world and offers 3 of **42 cards** across three rarities (Legendaries unlock at level 8), and they stack multiplicatively — Echo Strike, Cascade, Severance, Twin Sigil, Sigil Fracture (a second Sigil's Skill on `F`), Hollow Bloom, Doom Clock, Berserker's Pact, Time Fracture, Glass Storm, and friends. Between waves there's an 8-second breather, a 12% heal, and an **Altar** offering a choice of 2 boons.

Kills within 3s of each other build a **combo multiplier**: +3% damage per stack, up to 50.

---

## Technical notes

Everything is in one file with no external assets of any kind.

- **Three.js r128** from CDN. No `OrbitControls` (the orbit camera is hand-written), no `CapsuleGeometry` (capsules are built from a `LatheGeometry` profile — r128 predates it).
- **No `localStorage` / `sessionStorage`.** The session best lives in memory only.
- The player is an **articulated rig assembled from primitives** — nested joint Groups for hips, torso, neck, arms, legs and cloak, posed every frame by a procedural animator (speed-driven run cycle, idle bob, three attack poses, dash lean, airborne tuck, landing compression) with a per-Sigil weapon in the hand socket.
- All geometry is procedural, all textures are generated at runtime with `CanvasTexture`, and all audio is synthesized with the Web Audio API — oscillators, a noise buffer, and biquad filters. The music is a scheduled arpeggio that gains a layer every couple of waves.
- **Fixed 60 Hz logic timestep** with an accumulator; rendering interpolates between steps.
- **Pooled everything**: 250 projectiles, 500 particles (one `Points` draw call with a custom shader), 160 Essence motes, 60 damage numbers (DOM, projected), and a per-type FX mesh pool. No allocation in the hot loop — hot paths reuse module-level scratch `Vector3`s.
- Wisps render through a pair of `InstancedMesh`es with per-instance colour for hit flashes.
- `devicePixelRatio` is capped at 2.

Measured headless with 46 live enemies: **0.12 ms per logic step** (the 60 Hz budget is 16.6 ms) and roughly **20–50 draw calls** for the whole scene.

### Poking at it

The game exposes a debug handle on `window` for console tinkering:

```js
HOLLOW.startWave(10)      // jump straight to the Void Tyrant
HOLLOW.takeCard(HOLLOW.cardById.sfrac)
HOLLOW.S.dmg *= 10
HOLLOW.spawnEnemy('brood', 10, 10)
```
