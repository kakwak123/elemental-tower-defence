# Unity 2019.4 → Unity 6 Upgrade Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Move Elemental Tower Defence from Unity 2019.4.3f1 to Unity 6 LTS so the project builds, plays, and can be driven live by Claude Code through the Unity MCP bridge.

**Architecture:** Recover the missing scenes first, then walk the Editor up the supported LTS ladder (2019.4 → 2020.3 → 2021.3 → 2022.3 → 6000.x), one version per task, committing a known-good tree at every rung. The Built-in Render Pipeline is kept throughout — Unity 6 still supports it, so the version upgrade and any future URP migration stay separate, independently revertible projects.

**Tech Stack:** Unity 6 LTS, Built-in Render Pipeline, FMOD Studio Unity integration, TextMesh Pro (via com.unity.ugui), ProBuilder, LeanTween, `com.unity.pipeline` + Unity MCP for agent control.

**Spec:** `docs/superpowers/specs/2026-09-10-elemental-tower-defence-revival-design.md` — note that this plan **reverses** that spec's "Out of scope: Upgrading the Unity version" line at the user's explicit request (2026-09-11). Every other constraint in that spec still binds.

---

## Global Constraints

- **No Unity Editor on the development machine.** Verified 2026-09-11: no Unity Hub, no Editor, no `unity` CLI, no `Library/` folder. Registry shows only Node.js and VS Code. Every task below runs on the user's machine in the Editor; this repo can only prepare text files.
- **Target Editor version:** Unity 6 LTS, `6000.x`. Unity MCP requires **Unity 6 (6000.0) or later**; `com.unity.pipeline` (live Editor control) requires **Unity 6.0+**.
- **Upgrade path is sequential, not direct.** Unity's guidance is to upgrade one major version at a time: 2019.4 → 2020.3 → 2021.3 → 2022.3 → 6000.x. A direct jump is the most common cause of unrecoverable asset corruption on a gap this large.
- **Render pipeline stays Built-in.** `ProjectSettings/GraphicsSettings.asset:44` reads `m_CustomRenderPipeline: {fileID: 0}` — BiRP. This plan does not change it.
- **Nothing is claimed as working that was not actually verified in the Editor.** Carried verbatim from the spec's success criteria.
- **Commit at every rung.** A tree that opens cleanly in version N is committed before version N+1 is installed. This is the only rollback that exists.
- **The 4-person attribution in README.md must survive every task.** Contributors: John Minseok Kim, Jiawei Xu, Yanshuo Wang, Zi Chen Li.

---

## Blockers Found During Planning

Two things must be true before Task 2 can start. Neither was known when the revival spec was written.

### B1 — The game's two scenes are not in the repository

`Assets/Scenes/` contains `Level01.unity.meta` and `MainMenu.unity.meta` and **nothing else**. The `.unity` files are absent from disk and from every commit:

```
$ git ls-files Assets/Scenes/
Assets/Scenes/Level01.unity.meta
Assets/Scenes/MainMenu.unity.meta

$ git log --all -- Assets/Scenes/Level01.unity     # no output — never committed
```

The cause is the last three lines of `.gitignore`:

```
Assets/Scenes/MainMenu.unity
Assets/Scenes/Level01.unity
Assets/Plugins/FMOD/Cache/Editor/FMODStudioCache.asset
```

`ProjectSettings/EditorBuildSettings.asset` still lists both scenes as the build's scene 0 and scene 1. So this project currently opens into an empty game: no map, no waypoints, no turret nodes, no UI, no FMOD emitters. Every prefab in `Assets/Prefabs/` survives, but nothing is placed.

**This blocks the entire upgrade, not just part of it.** The verification method for every task below is "open the project and play a level". Without scenes there is nothing to play, and a silent scene-upgrade failure would be undetectable.

### B2 — No Editor on this machine

The spec's Constraint 1 still holds. Four Editor versions must be installed to walk the ladder, roughly 25–30 GB in total.

---

## File Structure

Files this plan creates or modifies, and what each is responsible for:

| Path | Responsibility | Changed in |
|---|---|---|
| `.gitignore` | Stop excluding the two scenes | Task 0 |
| `Assets/Scenes/Level01.unity`, `MainMenu.unity` | The playable game — recovered, then tracked | Task 0 |
| `docs/superpowers/plans/2026-09-11-unity-6-upgrade.md` | This plan; the upgrade log is appended to it | Every task |
| `Packages/manifest.json` | Package set; rewritten by each Editor, hand-edited three times | Tasks 2, 6, 7 |
| `ProjectSettings/ProjectVersion.txt` | Written by the Editor; the rung marker each commit records | Tasks 2–6 |
| `Assets/Plugins/FMOD/**` | Deleted wholesale and replaced with a current FMOD integration | Task 5 |
| `Assets/TextMesh Pro/**` | Deleted and re-imported from com.unity.ugui | Task 6 |
| `Assets/CustomShader/fog.shader`, `shining.shader` | Unchanged by the upgrade; ported only if Phase B runs | Task B1 |
| `.claude/settings.local.json` | Already holds the Unity plugin enable flag (done 2026-09-11) | — |

---

## Phase A — Version upgrade (BiRP retained)

### Task 0: Recover the two scenes and stop ignoring them

**Files:**
- Modify: `.gitignore` (the two `Assets/Scenes/*.unity` lines near the end)
- Create: `Assets/Scenes/Level01.unity`, `Assets/Scenes/MainMenu.unity` (recovered, not authored)

**Interfaces:**
- Produces: a working tree that opens in Unity 2019.4.3f1 into a playable Level01. Every later task's verification depends on this.

- [ ] **Step 1: Find the scenes**

They exist in exactly one of these places. Check in order and stop at the first hit:

```bash
# 1. The original group clone, if it is still on any machine you own
find ~ -path "*project-2-project2_group_29*/Assets/Scenes/*.unity" 2>/dev/null

# 2. Any other clone or backup copy of the coursework
find ~ -name "Level01.unity" 2>/dev/null
```

If neither hits, the scenes are only on a teammate's machine or in the COMP30019 submission archive. Ask Jiawei Xu, Yanshuo Wang, or Zi Chen Li for `Assets/Scenes/*.unity`, or pull them from the LMS submission bundle.

- [ ] **Step 2: Verify what you found is the right pair**

The `.meta` files in this repo pin the GUIDs the build settings reference. The recovered scenes must match, or the build settings break:

```bash
cd /c/Users/kakwa/Documents/GitHub/elemental-tower-defence
grep guid Assets/Scenes/Level01.unity.meta   # expect 315ed2e4cf2517049a5f55c4d3820aa4
grep guid Assets/Scenes/MainMenu.unity.meta  # expect 9c10e31a63989ed4db2bd2e69c9b177e
```

Copy the recovered `.unity` files in **without** their `.meta` files — keep the `.meta` files already in this repo, since those carry the GUIDs `EditorBuildSettings.asset` points at.

Expected: `Assets/Scenes/` now holds four files — two `.unity`, two `.meta`.

- [ ] **Step 3: Stop ignoring them**

```bash
cd /c/Users/kakwa/Documents/GitHub/elemental-tower-defence
sed -i '/^Assets\/Scenes\/MainMenu\.unity$/d; /^Assets\/Scenes\/Level01\.unity$/d' .gitignore
tail -3 .gitignore
```

Expected output — only the FMOD cache line survives from that group:

```
mono_crash.*.json
Assets/Plugins/FMOD/Cache/Editor/FMODStudioCache.asset
```

Leave the FMOD cache line alone: it is a genuine build artifact and should stay ignored.

- [ ] **Step 4: Confirm git now sees the scenes**

```bash
git status --short Assets/Scenes/
```

Expected:

```
?? Assets/Scenes/Level01.unity
?? Assets/Scenes/MainMenu.unity
```

If they still do not appear, the sed did not match — open `.gitignore` and delete the two lines by hand.

- [ ] **Step 5: Open in Unity 2019.4.3f1 and confirm the game still plays**

This is the baseline. Install Unity 2019.4.3f1 from the Hub's archive if it is not present, open the project, open `Assets/Scenes/MainMenu.unity`, press Play, start a level, place a turret, kill a wave.

Record in the log table at the bottom of this file: console error count, whether audio plays, whether the fog and stone shaders render.

Expected: the game plays as it did in 2020. If it does not, **stop** — you are debugging the original project, not an upgrade, and the two become much harder to tell apart once the Editor version changes.

- [ ] **Step 6: Commit the baseline**

```bash
git add .gitignore Assets/Scenes/Level01.unity Assets/Scenes/MainMenu.unity
git commit -m "Track the two game scenes instead of ignoring them

EditorBuildSettings has always referenced Assets/Scenes/MainMenu.unity and
Level01.unity, but .gitignore excluded both, so no clone of this repository
has ever contained a playable game - only the .meta files were tracked.

Recovered from the original group project and committed against the existing
.meta GUIDs, so the build settings entries resolve unchanged.

Verified: opens and plays in Unity 2019.4.3f1."
```

---

### Task 1: Install the Editor ladder

**Files:** none in the repo.

**Interfaces:**
- Produces: four installed Editors, so Tasks 2–6 never wait on a download.

- [ ] **Step 1: Install Unity Hub**

```powershell
winget install --id Unity.UnityHub -e
```

- [ ] **Step 2: Install the four Editors with the modules this project needs**

In the Hub, **Installs → Install Editor → Archive** for the three older versions, and the LTS tab for Unity 6. Install, in this order:

| Version | Why |
|---|---|
| 2020.3 LTS (latest patch) | Rung 1 |
| 2021.3 LTS (latest patch) | Rung 2 |
| 2022.3 LTS (latest patch) | Rung 3 |
| 6000.x LTS (latest patch) | Target |

For every one, tick **Windows Build Support (IL2CPP)**. Tick **WebGL Build Support** only on the Unity 6 install, and only if you still want the browser build the spec left as an open question.

- [ ] **Step 3: Verify**

```powershell
Get-ChildItem "C:\Program Files\Unity\Hub\Editor" | Select-Object Name
```

Expected: four directories — `2020.3.x`, `2021.3.x`, `2022.3.x`, `6000.x.y`.

- [ ] **Step 4: No commit** — nothing in the repo changed.

---

### Task 2: Rung 1 — Unity 2020.3 LTS

**Files:**
- Modify: `ProjectSettings/ProjectVersion.txt` (written by the Editor)
- Modify: `Packages/manifest.json` (rewritten by the Editor, plus two hand edits below)

**Interfaces:**
- Consumes: the playable baseline committed in Task 0.
- Produces: a tree that opens clean in 2020.3, which Task 3 consumes.

- [ ] **Step 1: Branch, so main keeps a working 2019.4 project**

```bash
cd /c/Users/kakwa/Documents/GitHub/elemental-tower-defence
git switch -c unity-6-upgrade
```

- [ ] **Step 2: Delete the stale import cache**

```bash
rm -rf Library/ Temp/ obj/
```

All three are gitignored. Forcing a full reimport on the new Editor is the point — a half-migrated `Library/` produces failures that look like asset corruption but are not.

- [ ] **Step 3: Open the project in Unity 2020.3 and let it upgrade**

Hub → **Open** → select the project folder → confirm the "upgrade to 2020.3" prompt. This takes a long time; the whole `Assets/` tree reimports, including the ~600 MB of vendored art.

- [ ] **Step 4: Triage the console**

Sort by error, and expect these three, which are known and specific to this project:

1. **`com.unity.progrids` fails to resolve.** ProGrids was discontinued; its snapping is built into the Editor from 2021 on. Remove the line:
   ```bash
   sed -i '/com.unity.progrids/d' Packages/manifest.json
   ```
2. **`com.unity.collab-proxy` warnings.** This is old Unity Collaborate, which you are not using — this project is on GitHub. Remove it:
   ```bash
   sed -i '/com.unity.collab-proxy/d' Packages/manifest.json
   ```
3. **FMOD errors.** Expected, and **not fixed at this rung** — the vendored integration is pre-2.02 and is replaced wholesale in Task 5. If FMOD errors are the only errors, that is a pass for this task.

Then reopen the Editor so the Package Manager re-resolves.

- [ ] **Step 5: Play the game**

Open `Assets/Scenes/Level01.unity`, press Play, place one turret of each element, let a wave through.

Expected: the game plays. Audio may be broken (FMOD). Fill in the log row at the bottom of this file.

- [ ] **Step 6: Commit the rung**

```bash
git add -A
git commit -m "Upgrade to Unity 2020.3 LTS (rung 1 of 4)

Dropped com.unity.progrids (discontinued; snapping is now built into the
Editor) and com.unity.collab-proxy (unused - this project is on GitHub).

FMOD errors are expected at this rung and are addressed in the FMOD task;
the vendored integration predates FMOD 2.02.

Verified: Level01 plays in 2020.3."
```

---

### Task 3: Rung 2 — Unity 2021.3 LTS

**Files:**
- Modify: `ProjectSettings/ProjectVersion.txt`
- Delete (conditionally): `Assets/ProBuilder Data/`

**Interfaces:**
- Consumes: the 2020.3 tree from Task 2.
- Produces: a 2021.3 tree for Task 4.

- [ ] **Step 1: Clear the cache and open in 2021.3**

```bash
rm -rf Library/ Temp/ obj/
```

Then Hub → Open with 2021.3, accept the upgrade prompt.

- [ ] **Step 2: Resolve the orphaned ProBuilder data**

`Assets/ProBuilder Data/` holds `Default Color Palette.asset` and `Default Material Palette.asset` authored by a much older ProBuilder. `com.unity.probuilder` is **not** in `Packages/manifest.json`, so these are orphaned assets whose scripts cannot resolve.

Check whether anything actually references them:

```bash
grep -rl "ProBuilder" Assets/Prefabs Assets/Scenes 2>/dev/null
```

If that returns nothing, delete the folder — it is leftover from the group's level blockout, not runtime content:

```bash
git rm -r --quiet "Assets/ProBuilder Data"
```

If it returns files, do **not** delete; add `com.unity.probuilder` through Package Manager instead.

- [ ] **Step 3: Play the game**

Same check as Task 2 Step 5. Record the log row.

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "Upgrade to Unity 2021.3 LTS (rung 2 of 4)

Removed the orphaned ProBuilder palette assets - the package is not in the
manifest and nothing in the scenes or prefabs references them.

Verified: Level01 plays in 2021.3."
```

---

### Task 4: Rung 3 — Unity 2022.3 LTS

**Files:**
- Modify: `ProjectSettings/ProjectVersion.txt`

**Interfaces:**
- Consumes: the 2021.3 tree from Task 3.
- Produces: a 2022.3 tree for Task 5.

- [ ] **Step 1: Clear the cache and open in 2022.3**

```bash
rm -rf Library/ Temp/ obj/
```

Hub → Open with 2022.3, accept the prompt.

- [ ] **Step 2: Verify the two custom shaders still compile**

This is the rung where hand-written CG shaders are most likely to complain. Select `Assets/CustomShader/fog.shader` and `shining.shader` in the Project window and read the Inspector's compilation status.

Both are plain `CGPROGRAM` vertex/fragment shaders against `UnityCG.cginc`, which the Built-in pipeline still supports — they are expected to compile **unchanged**. `shining.shader` already carries two auto-upgrade notes from a previous engine migration (`_World2Object` → `unity_WorldToObject`, `UNITY_MATRIX_MVP` → `UnityObjectToClipPos`), so it has survived this kind of jump before.

If either shows an error, record the exact message in the log table and fix only that error. Do not port them to HLSL here — that is Phase B.

- [ ] **Step 3: Play the game, checking the shaders visually**

Beyond the usual play test: look at a spawn door (fog curtain scrolls, edges fade out) and a dropped gem (rim glow visible against terrain). A shader that compiles but renders wrong is the failure mode that silently passes a console check.

- [ ] **Step 4: Commit**

```bash
git add -A
git commit -m "Upgrade to Unity 2022.3 LTS (rung 3 of 4)

Both custom shaders compile unchanged - they are Built-in-pipeline
CGPROGRAM shaders against UnityCG.cginc, which 2022.3 still supports.
Fog curtain and stone rim glow both verified rendering.

Verified: Level01 plays in 2022.3."
```

---

### Task 5: Replace the FMOD integration

**Files:**
- Delete: `Assets/Plugins/FMOD/**` (254 tracked files)
- Create: `Assets/Plugins/FMOD/**` from a current FMOD Unity integration
- Modify: `Assets/Prefabs/Blue_Gem Variant.prefab`, `Assets/Prefabs/Node.prefab`, and every other prefab carrying a `StudioEventEmitter` (rewritten by FMOD's migration tool)

**Interfaces:**
- Consumes: the 2022.3 tree from Task 4.
- Produces: working audio on a current FMOD, which Task 6 carries into Unity 6.

This runs **before** the Unity 6 rung deliberately. FMOD's own migration tooling does the work, and running it on 2022.3 keeps two independent failure sources apart.

- [ ] **Step 1: Confirm what you are replacing**

```bash
cd /c/Users/kakwa/Documents/GitHub/elemental-tower-defence
grep -n -A1 "EventRef" "Assets/Plugins/FMOD/src/Runtime/StudioEventEmitter.cs"
```

Expected:

```
9:        [EventRef]
10-        public string Event = "";
```

That `[EventRef] public string Event` shape is the pre-2.02 FMOD integration. FMOD 2.02 replaced it with an `EventReference` struct, which is why the prefabs currently serialize raw path strings:

```bash
grep -n "Event: event:/" Assets/Prefabs/*.prefab
```

Expected: `Blue_Gem Variant.prefab:29` (`event:/Sound Effects/GemCollect`), `Node.prefab:137` (`event:/Sound Effects/Kaching`), and others.

- [ ] **Step 2: Note which scripts touch FMOD**

Only four, and all of them go through `StudioEventEmitter`, whose API survives the version change:

```
Assets/Scripts/GemPickUp.cs:13      GetComponent<FMODUnity.StudioEventEmitter>().Play();
Assets/Scripts/NodeUI.cs:53,59      GetComponent<FMODUnity.StudioEventEmitter>().Play();
Assets/Scripts/shooting.cs:20       GetComponent<FMODUnity.StudioEventEmitter>().Play();
Assets/Scripts/UpgradePlayer.cs:12  public FMODUnity.StudioEventEmitter sound1;
```

None of them names an event path in C#, so **no gameplay script needs editing** — every event reference lives in prefab serialization, which the migration tool rewrites. This is what makes the task tractable.

- [ ] **Step 3: Delete the old integration with the Editor closed**

```bash
git rm -r --quiet Assets/Plugins/FMOD
```

Leave the banks alone — `Assets/StreamingAssets/Master.bank`, `Master.strings.bank`, and the copies under `Assets/Sound/Fmod/Build/Desktop/` are content, not integration code, and are already committed.

- [ ] **Step 4: Import a current FMOD Unity integration**

Download the FMOD for Unity package matching your FMOD Studio version from fmod.com and import it into the 2022.3 project.

- [ ] **Step 5: Point FMOD at the source project and run the migration**

**FMOD → Edit Settings**, set the Studio Project path to `Assets/Sound/Fmod/` (the `.fspro` and its `.cache/` are committed). Then run **FMOD → Update Event References**, which rewrites every `[EventRef] string` into an `EventReference`.

Expected: the tool reports the emitters it converted, matching the prefab list from Step 1.

- [ ] **Step 6: Play the game and listen**

Every sound the four scripts fire: gem pickup, turret placement ("Kaching"), node UI, player upgrade, shooting.

Expected: audio works. If a specific event is silent, its GUID did not resolve — re-run **Update Event References** with the Studio project open.

- [ ] **Step 7: Commit**

```bash
git add -A
git commit -m "Replace the vendored FMOD integration with a current release

The committed integration was pre-2.02: StudioEventEmitter exposed
[EventRef] public string Event, and prefabs serialised raw event paths.
FMOD 2.02 replaced that with the EventReference struct, so the old
integration cannot build against a supported FMOD or against Unity 6.

Ran FMOD > Update Event References to convert the emitters on
Blue_Gem Variant, Node, and the rest. No gameplay script changed - all
four FMOD call sites go through StudioEventEmitter.Play(), which is
unchanged across the version gap.

Verified: all game audio plays in 2022.3."
```

---

### Task 6: Rung 4 — Unity 6 LTS

**Files:**
- Modify: `ProjectSettings/ProjectVersion.txt`, `Packages/manifest.json`
- Delete: `Assets/TextMesh Pro/**`, then re-import
- Modify: `Assets/Scenes/Level01.unity`, `Assets/Scenes/MainMenu.unity` (font reassignment)

**Interfaces:**
- Consumes: the 2022.3 tree with working FMOD from Task 5.
- Produces: the Unity 6 project Task 7 connects the MCP bridge to.

- [ ] **Step 1: Clear the cache and open in Unity 6**

```bash
rm -rf Library/ Temp/ obj/
```

Hub → Open with 6000.x, accept the prompt.

- [ ] **Step 2: Fix TextMesh Pro, which is the one guaranteed break at this rung**

As of 2023.2 the TextMesh Pro package was merged into uGUI and `com.unity.textmeshpro` was deprecated. This project pins `"com.unity.textmeshpro": "2.1.1"` and vendors a matching `Assets/TextMesh Pro/` folder with 12 TMP shaders. Both must go.

With the Editor closed:

```bash
sed -i '/com.unity.textmeshpro/d' Packages/manifest.json
git rm -r --quiet "Assets/TextMesh Pro"
```

Reopen the Editor, then **Window → TextMeshPro → Import TMP Essential Resources**.

- [ ] **Step 3: Repair TMP text that lost its font**

Re-importing Essentials gives the shaders and default font new GUIDs, so UI text that referenced the old ones renders as boxes or vanishes. Open `MainMenu.unity` and `Level01.unity` and check every TMP object — the shop, the money and lives readouts, the wave counter, the tutorial text, the game-over and rounds-survived screens. Only two scripts drive TMP text: `WaveSpawner.cs` (`waveCountdownText`, `statusText`) and `PlayerStats.cs` (`life`, `gem`). `MoneyUI.cs`, `LivesUI.cs`, `RoundsSurvived.cs` and `Shop.cs` use legacy `UnityEngine.UI.Text`, which this step does not affect. Three prefabs also carry the TMP UGUI component (script GUID `f4688fdb7df04437aeb418b961361dc5`): `Assets/Prefabs/ShopPlayerUpgrade.prefab`, `Assets/Prefabs/Status.prefab`, `Assets/Shared/Prefabs/WorldSpaceLabel.prefab` — check them too.

> **Corrected 2026-12-05 (AGY audit):** this step previously listed `MoneyUI.cs`, `LivesUI.cs`, `RoundsSurvived.cs`, `TutorialManager.cs`, `Shop.cs` and `GameOver.cs` as the TMP scripts. None of them uses TMP; the list was guessed from file names. The two real TMP scripts and the three prefabs above were found with `grep -rln TMPro Assets/Scripts` and a grep for the TMP UGUI script GUID.

For each broken one, reassign the font asset in the Inspector. Save both scenes.

- [ ] **Step 4: Triage the rest of the console**

Two things will appear and are safe to leave:

- **A possible `FindObjectsOfType` obsolescence warning** from vendored code. No script in `Assets/Scripts/` calls `FindObjectOfType` or `FindObjectsOfType`. The only call sites in the tree are `Assets/LeanTween/Examples/Scripts/TestingUnitTests.cs:517` (a LeanTween example) and `Assets/Plugins/FMOD/src/Runtime/RuntimeManager.cs:54`, which Task 5 deletes with the old FMOD integration. Unity 6 prefers `FindObjectsByType`. A warning from vendored example code is not an error; leave it.
  *(Corrected 2026-12-05, AGY audit: this bullet previously said `FindObjectOfType` warnings would appear and deserved their own follow-up commit. There are no `FindObjectOfType` calls in the project.)*
- **`RaycastHit.rigidbody` at `shooting.cs:48` and `:71`.** This is *not* the removed legacy `Component.rigidbody` accessor; `RaycastHit.rigidbody` is current API and needs no change. Confirmed by reading both call sites.

- [ ] **Step 5: Play the game**

Full pass: main menu → level → place every turret type → survive several waves → die → rounds-survived screen. Check audio, fog, and gem glow.

- [ ] **Step 6: Commit**

```bash
git add -A
git commit -m "Upgrade to Unity 6 LTS (rung 4 of 4)

Dropped com.unity.textmeshpro 2.1.1 and the vendored Assets/TextMesh Pro
folder - TMP merged into com.unity.ugui as of 2023.2 and the standalone
package is deprecated. Re-imported TMP Essential Resources and reassigned
the font asset on the UI text that lost it.

A FindObjectsOfType obsolescence warning from the vendored LeanTween
example scripts, if it appears, is left alone; project scripts have no
FindObject(s)OfType calls.

Verified: full playthrough of Level01 in Unity 6 - all turret types, audio,
fog curtain, and gem rim glow."
```

---

### Task 7: Connect the Unity MCP bridge

**Files:**
- Modify: `Packages/manifest.json` (adds `com.unity.pipeline`)

**Interfaces:**
- Consumes: the working Unity 6 project from Task 6.
- Produces: a live Editor that Claude Code can read and drive — the reason this upgrade was undertaken.

The Claude Code side is already done: the `unity@unity-agent-plugin` marketplace plugin was installed at local scope on 2026-09-11 and its 31 skills are enabled. Only the Editor half remains.

- [ ] **Step 1: Install the Unity CLI and the pipeline package**

```bash
cd /c/Users/kakwa/Documents/GitHub/elemental-tower-defence
unity pipeline install
```

If `unity` is not on PATH, the `unity:unity-cli` skill's install section covers getting it.

- [ ] **Step 2: Start the bridge in the Editor**

With the project open in Unity 6: **Edit → Project Settings → AI → Unity MCP**. Confirm the bridge shows a green running indicator; press **Start** if it is stopped.

- [ ] **Step 3: Authorise Claude Code**

In the same panel, expand **Integrations**, find **Claude Code**, press **Configure**. Then in Claude Code run `/mcp` and confirm Unity is listed as connected. Unity raises a pending-connection notice on first contact — return to the MCP panel and press **Accept**.

- [ ] **Step 4: Verify the bridge end to end**

```bash
unity status          # expect an instance with state "ready"
unity command         # expect a list of commands the Editor exposes
```

Then, from Claude Code: *"Read the Unity console and summarise any warnings."* A real answer that matches what you see in the Editor means the bridge works.

If commands time out, check for Safe Mode first — the pipeline package does not load when the project has C# compile errors, so `unity status` cannot connect at all.

- [ ] **Step 5: Commit**

```bash
git add Packages/manifest.json
git commit -m "Add com.unity.pipeline for Unity MCP Editor control

Lets Claude Code drive the running Editor - read the console, inspect the
hierarchy, and run C# - instead of hand-editing scene and asset YAML.

Verified: unity status reports a ready instance and the console read-back
matches the Editor."
```

---

### Task 8: Merge and close out

- [ ] **Step 1: Confirm the branch is genuinely green**

Re-read the log table below. Every rung must have a filled-in row. Any row still saying "not run" means the ladder was skipped somewhere.

- [ ] **Step 2: Merge**

```bash
git switch main
git merge --no-ff unity-6-upgrade -m "Upgrade Unity 2019.4.3f1 to Unity 6 LTS"
```

- [ ] **Step 3: Update the README's version claim**

`README.md` describes the project as Unity 2019.4.3f1. Update it to the Unity 6 patch you landed on, and leave the credits table untouched.

- [ ] **Step 4: Amend the revival spec**

Add a line to `docs/superpowers/specs/2026-09-10-elemental-tower-defence-revival-design.md` under **Out of scope** recording that the Unity-version item was reversed on 2026-09-11, and point at this plan. Do not silently delete it — the spec's reasoning for deferring it was sound at the time.

---

## Phase B — BiRP → URP (optional, separate decision)

**Do not start this until Phase A is merged and has survived a few days of play.**

Unity 6 supports the Built-in pipeline fully, so nothing forces this. The case for it is that URP gets the current post-processing Volume framework, better mobile and WebGL performance, and is where Unity's tooling investment goes. The case against is that it touches every material in ~600 MB of vendored asset packs — CartoonCubeWorld, RPG Monster Wave PBR, EmaceArt_Swamp, Fantasy Skybox, RPGPP_LT, OpenMyGame LowPolyTowers, VoxelCharacters — and Unity's automatic material converter handles standard shaders well and hand-written ones not at all.

The concrete per-shader cost, since that was the original question:

### Task B1: Port the two custom shaders to URP

Both need the same four changes: `CGPROGRAM` → `HLSLPROGRAM`, `UnityCG.cginc` → URP's `Core.hlsl`, `sampler2D`/`tex2D` → `TEXTURE2D`/`SAMPLE_TEXTURE2D`, and material properties moved into a `CBUFFER_START(UnityPerMaterial)` block so SRP Batcher compatibility is not lost.

`shining.shader` also gets its rim term moved from object space to world space, because URP's `GetWorldSpaceViewDir` returns a world-space vector and converting it back to object space to match the old code would be pointless work. The rim is mathematically the same, except under non-uniform scale, where the world-space version is the more correct of the two.

**`shining.shader` — URP pass body:**

```hlsl
HLSLPROGRAM
#pragma vertex vert
#pragma fragment frag
#include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"

struct Attributes {
    float4 positionOS : POSITION;
    float3 normalOS   : NORMAL;
    float2 uv         : TEXCOORD0;
};

struct Varyings {
    float4 positionCS : SV_POSITION;
    float2 uv         : TEXCOORD0;
    float3 normalWS   : TEXCOORD1;
    float3 viewWS     : TEXCOORD2;
};

TEXTURE2D(_MainTex); SAMPLER(sampler_MainTex);

CBUFFER_START(UnityPerMaterial)
    float4 _MainTex_ST;
    half4  _RimColor;
    float  _RimPower;
    float  _RimIntensity;
    float  _Pulse;
    float  _PulseDepth;
CBUFFER_END

Varyings vert(Attributes v) {
    Varyings o;
    float3 positionWS = TransformObjectToWorld(v.positionOS.xyz);
    o.positionCS = TransformWorldToHClip(positionWS);
    o.uv         = TRANSFORM_TEX(v.uv, _MainTex);
    o.normalWS   = TransformObjectToWorldNormal(v.normalOS);
    o.viewWS     = GetWorldSpaceViewDir(positionWS);
    return o;
}

half4 frag(Varyings IN) : SV_Target {
    half4 c = SAMPLE_TEXTURE2D(_MainTex, sampler_MainTex, IN.uv);

    float3 N = normalize(IN.normalWS);
    float3 V = normalize(IN.viewWS);
    float rim = pow(saturate(1 - saturate(dot(N, V))), _RimPower);

    float pulse = 1;
    if (_Pulse > 0) {
        pulse = 1 - _PulseDepth * (0.5 - 0.5 * cos(_Time.y * _Pulse));
    }

    c.rgb += rim * _RimIntensity * pulse * _RimColor.rgb;
    return c;
}
ENDHLSL
```

Its SubShader tags become `Tags { "RenderPipeline"="UniversalPipeline" "RenderType"="Opaque" }`, and `FallBack "Diffuse"` becomes `FallBack "Universal Render Pipeline/Unlit"` — `Diffuse` does not exist in URP.

**`fog.shader`** takes identical treatment: same include, `_MainTex` and `_Mask` as `TEXTURE2D`/`SAMPLER` pairs, the six float/colour properties into `CBUFFER_START(UnityPerMaterial)`, and `"RenderPipeline"="UniversalPipeline"` added to its existing transparent tag block. Its `Blend SrcAlpha OneMinusSrcAlpha` / `ZWrite Off` / `Cull Off` state and the whole two-layer scrolling fragment body carry over unchanged — the maths uses nothing pipeline-specific.

Neither shader is the hard part. The hard part is the other several hundred materials, which is what the `unity:migrate-birp-to-urp` skill (now installed) is for, including the automatic material converter and the pink-material triage that follows it.

---

## Upgrade log

Fill a row in as each rung completes. An empty row means the rung was not verified, whatever the commit history says.

| Rung | Editor version | Console errors | Plays? | Audio? | Shaders render? | Notes |
|---|---|---|---|---|---|---|
| Baseline | 2019.4.3f1 | not run | — | — | — | |
| 1 | 2020.3.x | not run | — | — | — | FMOD errors expected |
| 2 | 2021.3.x | not run | — | — | — | |
| 3 | 2022.3.x | not run | — | — | — | |
| FMOD | 2022.3.x | not run | — | — | — | |
| 4 | 6000.x | not run | — | — | — | |
| MCP | 6000.x | not run | — | — | — | |

## Sources

- [Unity Manual — Upgrade your Unity project](https://docs.unity3d.com/6000.1/Documentation/Manual/upgrade-project.html)
- [Unity Manual — Upgrade to Unity 6.0 LTS](https://docs.unity3d.com/6000.5/Documentation/Manual/UpgradeGuideUnity6.html)
- [Unity — Unity MCP: how to get started](https://unity.com/blog/unity-ai-mcp-how-to-get-started)
- [Unity — Unity plugin for Claude Code](https://unity.com/blog/unity-plugin-for-claude-code)
- [Unity docs — Unity plugin for Claude Code setup](https://docs.unity.com/en-us/ai/unity-plugin/claude-code)
- [TextMesh Pro documentation, com.unity.ugui 2.0](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/TextMeshPro/index.html)
