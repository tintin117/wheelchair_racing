# CLAUDE.md — Wheelchair Racing Game

## Concept
A short, punchy racing game where players race in **racing wheelchairs**. The wheelchair is the *identity of the game*, not a cosmetic skin. Inspired loosely by F1 and Mario Kart, but deliberately neither.

## Design Pillars
1. **The chair IS the game.** Fun comes from mastering a physical, skill-based machine — closer to *Trials / Art of Rally / Descenders* than to kart racers.
2. **Two-arm control.** Two independently-driven wheels (one per arm) — a control language almost no racing game uses. This is the core differentiator.
3. **Short races.** 60–120 seconds. Replay for chair mastery and character variety.
4. **Collisions as a headline feature.** Low, wide racing chairs = satisfying contact. Getting clipped is a *control recovery test*, not just damage.
5. **Respectful tone.** Characters are athletes/competitors with personality, not punchlines. Chairs look like real racing wheelchairs (angled wheels, low profile = cool engineering objects). Playtest with real wheelchair users before launch.

## What We Deliberately Cut
- F1 tyre compounds, wear curves, fuel, lap-count strategy — "cosplay of depth," boring in short races.
- Mario Kart item/chaos-engine focus — that would make it a reskin. Chaos comes from *player error + contact*, not blue shells.

## Control Scheme (keyboard, decided)
Binary keys push the game toward a **rhythm/timing** skill model.

- **Left wheel = `F`, Right wheel = `J`** (home-row, two hands).
- Each key is a single **push stroke** (tap, not hold). Speed comes from **stroke cadence**, so the player physically feels effort.
  - Alternate `F J F J` cleanly → straight line, top speed.
  - Bias strokes to one side → turn (more bias = tighter + slower).
  - Spam one side → hard carve.
- **Stroke recovery window:** after a push, that wheel needs a brief beat before the next stroke lands at full power. Mashing → weak, slow, sloppy. Rhythm → fast, smooth. *This is the skill ceiling and the single most important feel parameter.*
- **Cornering = stroke balance.** No explicit steering. Turning sacrifices the clean alternation that gives top speed → natural tension between speed and cornering = the racing line, expressed through fingers.
- **Signature move — one-wheel pivot:** `Shift` + tap one side → lock one wheel, drive the other → spin in place / dime-turn hairpins. High skill, high style.
- **Collision recovery:** getting clipped veers/spins the chair; player fights it back with counter-bias strokes. Good players recover in a stroke or two.

### Control reference
| Action | Input |
|---|---|
| Build speed | Alternate `F`/`J` in rhythm |
| Go straight | Even alternation |
| Turn | Bias strokes to one side |
| Hard carve | Spam one side |
| Pivot | `Shift` + one side |
| Recover from hit | Counter-bias strokes |

## Core Loop
Find push rhythm → carve corners with asymmetric strokes + occasional one-wheel pivot → bump and get bumped, fight your line back → cleanest rhythm wins → replay to master the chair, then each character's slightly different handling. 60–120s per race.

## Characters (idea, tune for skill not chaos)
Distinct **innate handling traits** — the strongest hook, gives roster depth:
- **Bruiser** — wins collisions, heavier, slower rhythm.
- **Sprinter** — huge burst / high cadence ceiling, punishing recovery.
- **Endurance/steady** — forgiving rhythm, consistent.
- **Trickster/technical** — best pivot + cornering.

## Pit stop (optional, de-prioritized)
If included: a fast lane you *choose* to dive into mid-race for an instant burst/wheel-swap — a gamble, not a mandatory strategy chore. Build later, if at all.

## BUILD FIRST — Control Prototype
Do **not** build tracks, characters, or art yet. Build a chair on a flat grey plane and tune *only* the feel until alternating `F J F J` around the plane feels satisfying **with no goal at all**. If you just want to keep pushing around, the game works. If it feels fiddly/tiring, rethink before building anything else.

### Engine
Godot 4. Chair = `CharacterBody2D` or `RigidBody2D` with two impulse points (one per wheel).

### Parameters to tune (in priority order)
1. **Impulse per stroke** — speed added per push.
2. **Recovery window** — cooldown that punishes mashing. *Most important.*
3. **Turn torque per stroke** — rotation from one-sided pushing.
4. **Linear + angular drag** — coast-down and spin damping.
5. **Max speed cap** — ceiling for clean rhythm to chase.

## Tech Context
- Developer: experienced (Python/JS primary, C#/C++ intermediate), works in Godot 4 and Unreal.
- Target platform: keyboard (desktop). Mobile/gamepad would need a different control model.

## Open Questions / Next Steps
- Write the prototype script: input handling, stroke-with-recovery-window logic, asymmetric push physics.
- Tune the 5 feel parameters until the bare-plane test feels good.
- Only then: design 4–6 tracks (built around pivot-friendly hairpins) and finalize character traits.
