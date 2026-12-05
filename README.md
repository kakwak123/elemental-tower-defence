# Elemental Tower Defence

A tower-defence game you can also play as a first-person shooter.

Build turrets along the path like any tower defence — then drop into first person
as the wizard and fight the wave yourself. Enemies drop *elemental stones* you have
to physically run over to collect, which means every kill is a decision: hold your
position, or break formation to go pick up the money you just earned.

Built in Unity 2019.4 for COMP30019 (Graphics and Interaction) at the University of
Melbourne.

**▶ [Watch the gameplay video](https://www.youtube.com/watch?v=GP1lHn26D1w)**

---

## Contents

- [The idea](#the-idea)
- [Playing it](#playing-it)
- [Running it](#running-it)
- [How it works](#how-it-works)
  - [Two cameras, one player](#two-cameras-one-player)
  - [Custom shaders](#custom-shaders)
  - [Particle systems](#particle-systems)
  - [Code layout](#code-layout)
- [Designing it with players](#designing-it-with-players)
- [Known issues](#known-issues)
- [Credits](#credits)
- [Third-party assets and references](#third-party-assets-and-references)

---

## The idea

Most tower defence games make you a spectator. You place your towers, you press
start, and then you watch. The one thing this game changes is that you are *in* the
level — a wizard who walks the map, aims, and shoots alongside the turrets you built.

That single change pulls on everything else:

- **Money is physical.** Killing an enemy drops an elemental stone on the ground.
  It is not credited to you until you walk over it. Camping in a corner is safe and
  poor; wading into the path is lucrative and dangerous.
- **You have two viewpoints, and they are good at different things.** The bird's-eye
  plan view is where you think. First person is where you fight. Switching between
  them is a tactical act, not a settings toggle.
- **You upgrade too, not just your towers.** The same currency buys turret upgrades
  *or* your own damage and fire rate, so every stone is a bet on which of you should
  be doing the killing.

Clear all 20 waves to win. Lose all 20 lives and you retry with a different plan.

## Playing it

| Key | Action |
|---|---|
| `W` `A` `S` `D` | Move |
| `Space` | Jump (press twice to double-jump) |
| `C` | Switch between plan view and first person |
| `Mouse` | Aim (first person — cursor locks to the crosshair) |
| `Left click` | Magic attack |
| `B` | Open the shop / upgrade panel |
| `1` `2` `3` | Buy basic turret 1, 2, or 3 |
| `Q` | Upgrade your attack damage |
| `E` | Upgrade your fire rate |

**In plan view**, `WASD` moves the wizard along X and Z, and clicking the ground
fires a ray from the camera through the cursor and damages the enemy it hits
directly (`shooting.topDownShoot()`); there is no search for a nearby target, so a
click that misses deals no damage. Good for reading the board and placing turrets.

**In first person**, movement is relative to where you are facing and the mouse
controls yaw and pitch, like any FPS. Good for actually hitting things.

**Building a turret:** open the shop, pick one of the three basic turrets, then hover
a node on the map. Green means you can build there; red means the node is occupied or
you cannot afford it. A preview of the turret appears before you commit.

**Upgrading a turret:** click a built turret to open its upgrade window. The three
basic turrets branch into nine total. The same window sells the turret and frees the
node again.

> Tip: click the turret images when you're in plan view, and use the number keys when
> you're in first person. Reaching for the mouse mid-fight costs you.

## Running it

You need **Unity 2019.4.3f1** specifically — the project targets the built-in render
pipeline of that version and has not been migrated forward.

```bash
git clone https://github.com/kakwak123/elemental-tower-defence.git
```

The repository is around 600 MB because the Unity asset packs are vendored. For a
faster clone that skips the history:

```bash
git clone --depth 1 https://github.com/kakwak123/elemental-tower-defence.git
```

Then open the folder in Unity Hub.

> **The scenes are missing.** `Assets/Scenes/MainMenu.unity` and
> `Assets/Scenes/Level01.unity` were never committed: `.gitignore` excludes them and
> only their `.meta` files are in the repository. The project opens, but there is no
> menu or level to load until those two scene files are restored from the original
> group submission.

> **Do not distribute a player built with 2019.4.3f1.** Every Unity 2019.4 Editor
> before **2019.4.41f1** produces Windows, macOS, Linux and Android players affected
> by [CVE-2025-59489](https://nvd.nist.gov/vuln/detail/CVE-2025-59489), an argument
> injection flaw that lets a player load library code from an unintended location
> ([Unity security advisory](https://unity.com/security/sept-2025-01)). The advisory
> concerns built players, not the Editor. Before sharing a build, rebuild it with
> 2019.4.41f1 or later (a patch release on the same LTS line; not yet tried with
> this project), or run Unity's Binary Patch tool on the existing build.

Audio uses **FMOD 2.00.10**, which is included under `Assets/Plugins/FMOD`
(`FMOD.VERSION.number = 0x00020010` in `Assets/Plugins/FMOD/src/Runtime/wrapper/fmod.cs`).
*Corrected 2026-12-05 (AGY audit): this line previously said 2.00.08.*

## How it works

### Two cameras, one player

There are two cameras and exactly one of them is ever active. The plan camera sits
above the map. The first-person camera is parented to the wizard and
takes mouse input.

`CameraSwitch.SwitchCamera()` flips which is enabled and, critically, changes the
cursor mode with it — locked and hidden in first person so the crosshair *is* the
cursor, free in plan view so you can click nodes:

```csharp
public void SwitchCamera()
{
    if (isOnPlan)
    {
        planCamera.SetActive(false);
        playerCamera.SetActive(true);
        Cursor.lockState = CursorLockMode.Locked;
        isOnPlan = false;
    }
    else
    {
        planCamera.SetActive(true);
        playerCamera.SetActive(false);
        Cursor.lockState = CursorLockMode.None;
        isOnPlan = true;
    }
}
```

`MouseVision` handles look. Pitch is accumulated and clamped to ±60° so you cannot
roll the camera over your own head; yaw rotates the whole body rather than the camera,
so movement direction and view direction stay consistent.

### Custom shaders

Two shaders were written for this project, both in `Assets/CustomShader/`.

**`fog.shader`** — a fog curtain on the planes by the two doors where monsters spawn,
in the spirit of a Dark Souls boss gate. The naive version applies the fog texture
uniformly across the plane, which makes the plane's edges obvious and ruins the
effect. The fix is a mask texture that is opaque at the centre and fades toward the
border, dissolving the silhouette of the geometry.

Doing this as a shader rather than a particle system was a deliberate trade: far
cheaper per frame, and considerably less fiddly to author.

```hlsl
// fog.shader, fragment stage (excerpt)
float2 dir = _ScrollDir.xy;                // (-1, 1) by default, as in the original
float t = _Time.x * _ScrollSpeed;
float2 uvA = i.uv + dir * t;               // scroll the fog texture over time
fixed4 col = tex2D(_MainTex, uvA);
// ...optional second counter-scrolling layer...
col *= _Color * i.vertCol;
col.a *= tex2D(_Mask, i.uv2).r;            // mask: opaque centre, fading to the border
return col;
```

**`shining.shader`** — a rim-light on the elemental stones. The dot product of the
surface normal and the view direction approaches zero at the silhouette of an object,
so `1 - dot(N, V)` is a ready-made edge mask. That drives colour strength, with
`_RimPower` controlling falloff and `_RimColor` the tint.

This is a gameplay decision dressed as a graphics one: the stones are the game's
currency and you must physically find them on a cluttered map, so they need to read
instantly against the terrain. Making them glow at the edges is what makes that work.

The pipeline itself is deliberately simple — vertex and fragment stages only, no
tessellation.

### Particle systems

Most effects come from free Unity Store packs, but three were built for the game:

- **Advanced bullet turret impact** — an unlit material with a hand-made texture,
  triggered on bullet contact.
- **Campfire** — a cone emitter with size-over-lifetime curving downward, so flames
  appear to be born at the logs rather than in mid-air, plus a rotating flame texture
  in the emission.
- **Burning enemies** — the advanced flame turret applies a damage-over-time effect,
  and the attached particle system is a modified store asset that tracks the enemy as
  it walks.

<p align="center">
  <img src="Gifs/curve.PNG" height="300" alt="Size-over-lifetime curve for the campfire particle system">
</p>

### Code layout

All of the project's own code is in `Assets/Scripts/` — about 1,800 lines across 34
files. Everything else under `Assets/` is vendored art, audio, or tooling.

| Area | Files |
|---|---|
| Waves and enemies | `WaveSpawner`, `Wave`, `Enemy`, `EnemyMovement`, `Waypoints` |
| Turrets | `Turret`, `BulletTurret`, `LaserTurret`, `FlameTurret`, `Bullet`, `TurretBlueprint` |
| Building | `Node`, `NodeUI`, `BuildManager`, `Shop` |
| Player | `Playermovement`, `shooting`, `MouseVision`, `UpgradePlayer`, `GemPickUp` |
| Cameras | `CameraSwitch`, `MainCameraController` |
| Game state | `GameManager`, `PlayerStats`, `RoundsSurvived`, `GameOver`, `CompleteLevel` |
| UI and flow | `MainMenu`, `PauseMenu`, `LivesUI`, `MoneyUI`, `UpgradeUI`, `SceneFader`, `TutorialManager` |

Enemies follow a fixed path rather than navigating. `Waypoints` collects the path
blocks into a static array at startup and `EnemyMovement` walks the enemy from one to
the next, requesting the following waypoint once it comes within 0.4 units. Reaching
the end costs the player a life.

## Designing it with players

The game was evaluated with real players rather than by guesswork, using a
questionnaire, structured interviews, cooperative evaluation, think-aloud protocol,
and post-task walkthroughs. Two criticisms came back repeatedly:

**The wave timer was contentious.** Many testers wanted to start each wave themselves
so they could lay out towers deliberately. Others said the timer was the best thing
about it and supplied the pressure. This was a genuine split, not a defect.

**The shooting deserved more.** Almost everyone agreed the first-person element —
the thing that makes the game distinct — was underdeveloped, and that the wizard
should grow visibly stronger as a run progresses.

### What changed as a result

The original design gave every tower and monster an *element*, with elemental
interactions between them and upgrades paid for in matching elemental stones. Testing
killed it. Players consistently found the upgrade system clunky, and either unbalanced
or simply unreadable — largely because the available art could not communicate which
element anything actually was, and because reading that detail from a first-person
angle in a busy fight is hard.

Rather than defend the idea, it was cut. Elemental stones became a straightforward
bonus currency and the upgrade paths were flattened into something legible.

Added in response to feedback: enemy health bars, the turret upgrade UI, sound
effects, more turret variety, the mage power-up, and fixes to UI anchoring in
fullscreen.

Cutting the mechanic the game is named after is the most interesting decision in this
project. The evaluation said it was not working, and the evaluation won.

## Known issues

Open, carried over from the original submission:

- Audio does not work on macOS.
- Turret upgrades have no keyboard shortcuts; they are mouse-only.
- Game state lives in mutable `static` fields (`PlayerStats.Money` / `.Lives` /
  `.Rounds`, `WaveSpawner.EnemiesAlive`, `Waypoints.points`,
  `GameManager.GameIsOver`). These outlive scene loads, which is a standing
  hazard rather than a specific bug — it is what made the retry soft-lock below
  possible.

Open, found since the submission:

- The pinned Editor, Unity 2019.4.3f1, builds players affected by
  CVE-2025-59489. See the note under [Running it](#running-it).

### Fixed since the submission

Found by reading the source rather than by playing, and **not yet confirmed in
the Editor** — see the commit messages:

- **Retry soft-locked the game.** `WaveSpawner.EnemiesAlive` is static and was
  never reset, so enemies destroyed by a scene reload left the count above zero
  permanently and no wave ever spawned again after a retry.
- **The laser turret's slow never applied.** An unconditional speed reset in
  `Enemy.Update()` was true from every enemy's first frame and cancelled it.
- **Burning enemies leaked their flame effect** when killed by anything other
  than the burn tick, or when they reached the end of the path.
- **The HUD allocated a string every frame** for values that change a few times
  per wave.
- **The fog shader had no render queue tags** (`Fog.mat` already forced queue
  3000, so the shipped material was unaffected; the tags matter for any other
  material using the shader) and accumulated its scroll offset in `fixed`
  precision; the rim light was computed per-vertex, making it faceted on
  low-poly meshes.

## Credits

Originally built as a group project for COMP30019 at the University of Melbourne.

| Contributor | Work |
|---|---|
| **John Minseok Kim** | Monster spawning and wave logic, camera switching, input, monster prefabs and drops, upgrade / player-status / game-status UI, background music and sound effects, pause and start menus, aiming, game balance |
| **Jiawei Xu** | Turret UI, prefabs and code, shop, in-game tutorial, fog shader, enemy on-fire particle system, bullet explosion particles |
| **Yanshuo Wang** | Flame effects, cameras, FPS and top-down shooting, shaders, player movement and shooting consistency across both views |
| **Zi Chen Li** | Map design, assets and prefabs, game pitch, player feedback sessions and interviews, monster wave logic, camera tuning for both views, movement tuning, game balance, sound effects |

This repository is a personal archive maintained by
[@kakwak123](https://github.com/kakwak123). The work is the group's.

## Third-party assets and references

Most 3D models, textures, and many particle effects are free assets from the Unity
Asset Store, vendored under `Assets/`. Simple geometry was built from Unity primitives
using ProBuilder and ProGrids.

- **FMOD** — audio engine and scripts
- **LeanTween** — UI and transition tweening
- **TextMesh Pro** — text rendering

Learning references used during development:

- [Tower defence series](https://www.youtube.com/watch?v=beuoNuK2tbk&list=PLPV2KyIb3jR4u5jX8za5iU1cqnQPmbzG0) — Brackeys
- [Fog shader](https://www.youtube.com/watch?v=0GVv5Qh48FU)
- [Surface shader](https://www.youtube.com/watch?v=xpBCK9U4G84&t=126s)
- [FPS controller](https://www.youtube.com/watch?v=_QajrabyTJc)
