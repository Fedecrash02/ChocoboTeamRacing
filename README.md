<div align="center">

<img src="images/logo.png" width="240">

# CHOCOBO TEAM RACING

[![release](https://img.shields.io/github/v/release/Fedecrash02/ChocoboTeamRacing?color=orange)](https://github.com/Fedecrash02/ChocoboTeamRacing/releases/latest)
[![downloads](https://img.shields.io/github/downloads/Fedecrash02/ChocoboTeamRacing/total?color=brightgreen)](https://github.com/Fedecrash02/ChocoboTeamRacing/releases)
[![stars](https://img.shields.io/github/stars/Fedecrash02/ChocoboTeamRacing?style=flat&color=blue)](https://github.com/Fedecrash02/ChocoboTeamRacing/stargazers)
![emulator](https://img.shields.io/badge/emulator-DuckStation-brightgreen)
[![last commit](https://img.shields.io/github/last-commit/Fedecrash02/ChocoboTeamRacing)](https://github.com/Fedecrash02/ChocoboTeamRacing/commits)

**All ten tracks of *Chocobo Racing* (PS1, 1999), playable inside *Crash Team Racing* (PS1, NTSC-U).**

[Download](https://github.com/Fedecrash02/ChocoboTeamRacing/releases/latest) · [Installation](#installation) · [Screenshots](#screenshots) · [Features](#features) · [For modders](#technical-notes-for-modders) · [Report a bug](https://github.com/Fedecrash02/ChocoboTeamRacing/issues)

</div>

---

A romhack by **Fedecrash02**, dedicated to the Italian community *La Cloaca di CTR*.
Distributed as an `.xdelta` patch: you need your own clean copy of Crash Team Racing.

> [!IMPORTANT]
> This hack runs **only on DuckStation**, with the settings listed below. It needs 8 MB of RAM, so it does not boot on a real console or on a default emulator setup.

- [Features](#features)
- [Screenshots](#screenshots)
- [Installation](#installation)
- [Who did what](#who-did-what)
- [Technical notes for modders](#technical-notes-for-modders)
- [Custom code](#custom-code)
- [Bugs worth knowing about](#bugs-worth-knowing-about)
- [Known limits](#known-limits)
- [Credits](#credits)

---

## Features

### Tracks

Geometry, textures, animated textures, moving objects, music and shortcuts come from Chocobo Racing and are converted to CTR's native formats. Each track replaces a CTR one:

| Track | CTR slot replaced | Relic time | Dev time (Relic Race) | Dev time (Time Trial) |
|---|---|---|---|---|
| Cid's Test Track | Crash Cove | 0:35 | 0:29.50 | 1:44.56 |
| Moogle Forest | Roo's Tubes | 0:50 | 0:46.00 | 1:54.40 |
| The Ancient Gate | Tiger Temple | 0:40 | 0:37.00 | 1:58.69 |
| Mythril Mines | Coco Park | 0:38 | 0:31.70 | 1:59.46 |
| The Black Manor | Mystery Caves | 0:55 | 0:44.50 | 2:43.60 |
| Floating Gardens | Blizzard Bluff | 0:48 | 0:39.86 | 2:36.19 |
| Gingerbread Land | Sewer Speedway | 1:45 | 1:33.19 | 3:24.43 |
| Vulcan-O Valley | Dingo Canyon | 1:40 | 1:40.00 | 2:55.80 |
| Fantasia | Papu's Pyramid | 0:38 | 0:38.00 | 2:39.40 |
| F.F. VIII Circuit | Dragon Mines | 1:42 | 1:42.00 | 3:16.69 |

Chocobo Racing has no turbo pads. All pads, item crates, time crates and C-T-R letters were placed for this hack, and some tracks gained new shortcuts and drivable walls.

### Modes

- **Token Adventure**: the ten tracks in a row. Win each race *and* collect the C, T and R letters to move on. An in-game timer (IGT) adds up your winning times.
- **Time Trial** and **Relic Race**, both with developer times to beat.
- **Arcade** and **VS**.
- **Difficulties**: Medium, Hard, S-Hard and U-Hard in Arcade; Hard, S-Hard and U-Hard in Token Adventure. U-Hard is optional: nothing requires it.
- **Completion page**: tokens, relics and both sets of dev times make up 99%. Finishing Token Adventure with an IGT under 30:00 is the last 1%. The page can also save and load your progress.

### New characters

| Character | Replaces | How to unlock |
|---|---|---|
| Cloud | N. Tropy | Beat any Time Trial dev time |
| Chocobo | Penta Penguin | Finish Token Adventure on S-Hard (U-Hard counts too) |
| Squall | Fake Crash | Win all 10 relics, or beat any Relic Race dev time |

Chocobo and Squall use the maxed-out stats Penta has in the European and Japanese versions of CTR.

### Everything else

- Real 16:9 rendering and a turbo reserves bar.
- Random CPU opponents, who change lanes and actively overtake each other.
- Highest-detail kart models at normal race distances.
- Chocobo Racing music on the tracks, in the menu and at the end of a race.
- No boot logos: the game goes straight to the main menu.

---
## Screenshots

| | |
|:---:|:---:|
| <img src="images/Menu.jpg" width="400"> | <img src="images/Arcade.jpg" width="400"> |
| <img src="images/Completion.jpg" width="400"> | <img src="images/Unlockables.jpg" width="400"> |
| <img src="images/RelicRace.jpg" width="400"> | <img src="images/DEVTimes.jpg" width="400"> |

---

## Installation

### 1. Check your copy of the game

*Crash Team Racing (USA)*, SCUS-94426, as a single `.bin` file (MODE2/2352):

| | |
|---|---|
| Size | 605,698,800 bytes |
| MD5 | `ab95bfca8a4bb3d90daa6519acf6e944` |
| SHA-256 | `f780bf2331476aabfc00772fa758b12dd95ebfbc907968132cbd3cdd4e2c07c0` |

On Windows: `certutil -hashfile "CTR - Crash Team Racing (USA).bin" SHA256`

### 2. Apply the patch

In your browser, with [this online patcher](https://kotcrab.github.io/xdelta-wasm/): pick the clean `.bin` as the source file and `ChocoboTeamRacing.xdelta` as the patch, then save the result as `ChocoboTeamRacing.bin`.

Or from the command line, with xdelta3:

```
xdelta3 -d -s "CTR - Crash Team Racing (USA).bin" "ChocoboTeamRacing.xdelta" "ChocoboTeamRacing.bin"
```

Or with **Delta Patcher**: pick the clean `.bin` as *Original file* and the `.xdelta` as *XDelta patch*. Keep a backup, because it can overwrite the original.

The result must have this SHA-256:

```
21c9faf78526e344d9af0905ba12387f809da70a93b4501d0096f891f1211d2e
```

### 3. Create the `.cue`

Next to the new `.bin`, create a text file called `ChocoboTeamRacing.cue` with this content:

```
FILE "ChocoboTeamRacing.bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
```

### 4. Set up DuckStation

Set these for this game only (right click on the game > *Properties*).

| Setting | Value |
|---|---|
| Enable 8MB RAM (Dev Console) | **On** |
| Enable Clock Speed Control | **On, 1000%** |
| Enable Recompiler ICache | **On** |
| CD-ROM Read Speedup | **Maximum** |
| CD-ROM Seek Speedup | **Maximum** |
| Aspect Ratio | **16:9** |
| Widescreen Rendering | **Off** (the game is already 16:9; turning it on stretches the image twice) |
| Preload Image to RAM | Optional |
| PGXP Geometry Correction | Optional |

Use memory card saves. Save states made with another version of the patch will not work.

---

## Who did what

This project was made by one person working with an AI, and we would rather be upfront about it.

**Fedecrash02 (human)**: author and director.
- Had the idea, and decided what the hack should be, mode by mode and screen by screen.
- Fixed textures, placed turbo pads, item crates, time crates and letters by hand in Blender.
- Designed the shortcuts and drivable walls.
- Supplied the source models for Cloud and Squall.
- Set all the dev times.
- Playtested build after build, and found most of the bugs described below.
- Wrote the credits.

**Claude (AI, by Anthropic)**: programming and porting.
- Worked out the file formats, using community documentation and the original bytes on disc.
- Wrote the converters for tracks, collision, visibility, music and previews.
- Wrote the C code injected into the game and all the executable patches.
- Built the character models, icons, minimaps, menus and CPU paths.
- Wrote the tools that turn Blender scenes back into game data.
- Ran automated checks and emulator measurements, and wrote this README.

---

## Technical notes for modders

Addresses refer to **SCUS-94426 (NTSC-U, build 926)**. All values are little endian. `gGT` is the GameTracker at `0x80096B20`.

### How it fits together

```
Chocobo Racing disc --> track converter --> .lev / .vrm for 1P, 2P, 3-4P, time trial
                    --> music converter --> CSEQ songs + sound banks
Blender scenes      --> pads, crates, letters, walls
C source            --> payload (three zones above the game's own memory)
                              |
clean CTR disc ---------------+--> new disc --> EDC/ECC rebuilt --> .xdelta --> round-trip check
```

New files are **appended to the end of the disc** and only their index entries change, so original sectors mostly stay where they are. `BIGFILE.BIG` entries are `{sector, size}` pairs relative to the start of the file, and an entry can point past its end.

Every patch **asserts the original instruction before overwriting it**. If the byte is not what we expect, the build stops. It costs nothing and catches wrong offsets immediately.

### Memory map

| Address | Contents |
|---|---|
| up to `0x80700000` | The game's own heap (`MEMPACK_Init` raised from 2 MB to 7 MB at `0x8003C638`) |
| `0x80700000` | Payload, zone 1: per-frame code and hooks (64,944 bytes) |
| `0x80710584` | Current song, moved here from `0x80090584` (22 KB was too small) |
| `0x80740000` | Nearby-quadblock lists, 2,048 entries per player |
| `0x80750000` | Cloud and Squall: models, textures, icons (about 129 KB) |
| `0x80790000` | Payload, zone 2: records, completion page, credits, overtaking |

### Injecting the code

The payload is appended to the executable, together with a small stub that becomes the new entry point. The stub copies each block to its final address and jumps to the original entry at `0x8007793C`.

After that, one patched instruction does most of the work: the `jal MainFrame_RenderFrame` at `0x8003CEAC` calls our `frame()` instead. That gives us one call per frame, and `frame()` ends by calling the original renderer.

Two small tables inside the payload drive everything else:

- **Hooks**: `{address, replacement, trampoline}`. The build script moves the first two instructions of the target into the trampoline and writes a jump over them. It refuses if either one is a branch or a jump.
- **Links**: `{address, expected value, replacement}`. This redirects a single `jal` or a function pointer, including inside overlays.

### Tracks

A CTR *quadblock* is a 3x3 vertex grid with four textures. Each visible Chocobo Racing face becomes one, with real interpolated midpoints. Collision goes into separate invisible quadblocks.

| Track | Source faces | Quadblocks | Vertices | Checkpoints | Turbo pads |
|---|---|---|---|---|---|
| Cid's Test Track | 5,300 | 5,931 | 35,098 | 169 | 7 |
| Moogle Forest | 3,604 | 4,340 | 26,878 | 194 | 6 |
| The Ancient Gate | 4,282 | 5,728 | 34,997 | 233 | 12 |
| Mythril Mines | 5,703 | 6,846 | 36,030 | 240 | 10 |
| The Black Manor | 4,939 | 6,058 | 36,049 | 250 | 8 |
| Floating Gardens | 7,679 | 9,107 | 56,781 | 250 | 10 |
| Gingerbread Land | 9,084 | 10,148 | 61,241 | 250 | 15 |
| Vulcan-O Valley | 6,388 | 8,473 | 47,502 | 250 | 13 |
| Fantasia | 7,737 | 10,279 | 59,960 | 250 | 14 |
| F.F. VIII Circuit | 4,677 | 6,083 | 38,832 | 250 | 19 |

*Single-player version of each track.*

Things that matter if you build your own:

- **More than 4,096 quadblocks**: overlays 226-229 mask the visibility index with `andi t1, t1, 0x1FC`. Changing it to `0x7FC` allows 16,384.
- **More than 32,768 vertices**: the 1P and 2P overlays read a vertex index as signed (`lh s3, 0x10(t8)`). Use `lhu`.
- **Primitive memory**: doubled through the shifts at `0x8003B250`, `0x8003B27C` and `0x8003B2A4`, plus the per-level size tables.
- **Midpoints must be real**: at medium range the game averages the corner UVs across all nine vertices. Collapsed midpoints show the texture two or four times.
- **No z-buffer**: quads are sorted by their furthest depth. We search the draw-order offsets automatically by rendering each track with and without a z-buffer and counting wrong pixels. On Mythril Mines that went from 27,450 to 4,299.
- **Visibility** is computed by rendering the track from points along the road, in four directions and at several camera heights.
- **Checkpoints**: 255 at most, because links are single bytes. Longer tracks have to be thinned out.
- **Drivable walls**: a quadblock's `mulNormVecY` (`+0x3B`) keeps the kart glued to steep surfaces. Sewer Speedway uses `-127`, and so do the new shortcuts here.
- **Starting grid**: all 18 original tracks share the same layout. Copy it exactly, or the intro camera jumps at the end.

### Turbo pads

A pad is a visible animated quad plus an invisible trigger 16 units above it (flags `0x9840`; terrain 1 is a normal pad, 2 a super pad). Split the visible part into four quadblocks, or from far away you will see half an arrow.

### CPU paths and overtaking

Each track has three paths. CPU karts follow the points **literally**, so a kink in the path is a kart that visibly teleports.

- Each point can carry a lane change: `target_path << 10 | target_point`, or `0xC00` for none. In the original tracks we measured, most points have one, usually at an angle of about 18 degrees and 600-1,500 units long.
- We generate them on 75-99% of points. A change is accepted only if the straight line stays on the road, without crossing walls or posts.
- Lane changes alone are not enough. CTR steers each CPU towards a gap from the leading player that depends on its race position, so the karts settle into a queue. Every few seconds we therefore give one CPU some turbo until it passes the kart ahead. If a player sits between them in the standings, it doesn't happen.
- In roughly 70 seconds of racing, CPU overtakes went from 2-17 to 13-26, depending on the track. Three original CTR tracks gave 24-51 with the same measurement.

### Real 16:9

The projection matrix is scaled by 3/4 on X in `PushBuffer_SetMatrixVP`, and the frustum is widened to match. For the 2D elements, we let the original function draw, then walk the GPU packets it has just written and squeeze them around a sensible anchor: their own centre, the group's centre or the screen edge. This works without reimplementing any HUD function. The idea, and the reserves bar, come from CTR-ModSDK and CTR Unlimited.

### Music

Chocobo Racing uses Square's **AKAO** sequencer; CTR uses **CSEQ** plus the sample banks in `KART.HWL`. The converter translates notes, envelopes, pan sweeps, vibrato, portamento and key-split instruments. We checked it note by note against a log of the original game's sound chip writes: 4,736 of 4,738 notes matched on Cid's Test Track, and 6,654 of 6,654 on The Ancient Gate.

- CTR can only restart a song from the beginning. For an intro followed by a loop, we move each track's start pointer while the song plays.
- `LOAD_HowlSectorChainStart` is patched so new banks can live at the end of the disc.

### Characters

- **Cloud** and **Squall** are full 3D models converted to CTR's compressed format, posed in the seat with their hands following the steering wheel in every animation.
- **Chocobo** keeps the look of the original. Chocobo Racing characters are sprites, so the body, wings and legs are textured quads whose vertices are rewritten every frame to face the camera, sitting in a real CTR kart.
- A CTR model can have at most 511 texture entries (9-bit index). Squall uses 506.

### Saving extra progress

`timeTrialFlags` (`0x8008E6F4 + 0x124 * level + 0x120`) has spare bits, and CTR already merges them with the memory card on every save and load. Using them gives you persistent flags without touching the save format:

| Bit | Meaning |
|---|---|
| `0x100` | Relic won on this track |
| `0x200` | Token won on this track |
| `0x400` (level 3 only) | Token Adventure under 30 minutes |

### Difficulty

It is a single number at `gGT + 0x1EBC`:

| Easy | Medium | Hard | S-Hard | U-Hard |
|---|---|---|---|---|
| `0x50` | `0xA0` | `0xF0` | `0x140` | `0x280` |

CTR interpolates its CPU parameters from it, and also accepts values beyond the original range. S-Hard is the value used by the game's own "super hard" cheat; U-Hard is CTR Unlimited's.

---

## Custom code

About 9,000 lines of C and Python were written for this project. The source isn't in this repository, so here is what each part does.

### C code running inside the game

| File | What it does |
|---|---|
| `payload.c` | Entry point called every frame. Billboards, rotating and moving objects, animated textures at a distance, music loops, 16:9 squeeze, reserves bar, Penta's EU/JP stats, and the hook table |
| `token.c` | Token Adventure: track sequence, IGT, results screen, custom pause menu, unlocks and the "save game?" prompt |
| `relic.c` | Relic Race from the main menu, with a single relic and time per track |
| `record.c` | Fills the leaderboards with CPU and dev times, merging them into existing saves without losing the player's own |
| `progressi.c` | Completion and Unlockables pages, with memory card save and load |
| `crediti.c` | Starts and ends CTR's credits scene with our own text |
| `avversari.c` | Random CPU line-ups for 1P and 2P, replacing `LOAD_Robots1P` and `LOAD_Robots2P` |
| `sorpassi.c` | CPU overtaking |
| `piloti.c` | Swaps in the Cloud and Squall models, faces, icons and names |
| `chocobo.c` | Draws Chocobo's camera-facing parts, icon, name and voice |
| `coda.c` | Container for the second code zone |

### Conversion tools (Python, plus two C helpers)

| File | What it does |
|---|---|
| `dump_chocobo_track.py` | Reads tracks, textures, animations and collision from the Chocobo Racing disc |
| `build_ctr_track.py` | Main converter: writes the `.lev` and `.vrm` files, checkpoints, CPU paths, pads, shortcuts and minimap |
| `ctr_mesh.py`, `ctr_vram.py`, `ctr_lev.py` | Quadblocks, texture packing, and `.lev` reading and writing |
| `visibility.c` | Renders the track to find what is visible from each point |
| `tune_order.py`, `render_checks.py` | Automatic draw-order search and test renders |
| `traguardo.py` | Fixes the checkpoint of the road around the finish line |
| `chocobo_music.py` | AKAO to CSEQ and sound banks |
| `ctr_arrivo.py`, `xa_enc.c` | End-of-race music as XA audio |
| `ctr_menu.py`, `ctr_video.py`, `ctr_crediti.py` | Logo, names, minimaps, MDEC preview videos and credits text |
| `piloti/` | Converts and poses the character models |
| `chocobo_vram.py` | Finds free video memory for Chocobo on each track and in each mode |
| `ctr_exe.py` | All executable and overlay patches |
| `make_xdelta.py` | Builds the disc, recalculates EDC/ECC, creates the patch and verifies it |
| `check_ctr_track.py` | Consistency checks on the finished files |

### Blender tools

| File | What it does |
|---|---|
| `lettere.py` | Exports each track to a Blender scene, then reads back pads, crates and letters |
| `bordi.py` | Makes the invisible walls editable in Blender and writes them back |
| `prova_in_gioco.py`, `prova_casse.py` | A Blender button that puts the open track on a test disc and boots straight into the race |

### Two short examples

<details>
<summary><b>One bitmask instead of a chain of comparisons</b>: who gets Aku Aku</summary>

CTR compares the character ID against five values to choose between Aku Aku and Uka Uka. The HUD icon has its own separate list, which leaves out Penta. That's why Penta uses Aku Aku but shows Uka Uka's icon. We replaced both checks with the same mask, which fits in the original space:

```asm
; v1 = character ID, returns v0 = 1 for Aku Aku
ori   v0, zero, 0x70C9   ; bits 0, 3, 6, 7, 12, 13, 14
srav  v0, v0, v1
jr    ra
andi  v0, v0, 1
```

Patched at `0x80064C00` (`VehPickupItem_MaskBoolGoodGuy`) and, inline, at `0x800509C8` (`UI_Weapon_DrawSelf`).
</details>

<details>
<summary><b>CPU overtaking</b>: the core of it (simplified)</summary>

```c
/* called once per game frame, after the green light */
if (push > 0) {
    if (!cpu_ok(attacker) || !cpu_ok(prey) ||
        RANK(attacker) != RANK(prey) + 1 || apart(attacker, prey) > 4500)
        push = 0;                                    /* passed it, or lost touch */
    else if (push--, RESERVES(attacker) < 0x40)
        VehFire_Increment(attacker, 0x100, 2, 0x100);
    return;
}
if (--rest > 0) return;
/* otherwise pick a random CPU with another CPU one position ahead,
   less than 3200 units away: push = 240 frames, rest = 45-134 frames */
```

`VehFire_Increment` is the game's own function at `0x8005ABFC`, so flames and speed behave as usual.
</details>

---

## Bugs worth knowing about

These are limits or bugs in the original game that only show up when you push it. They took the longest to find, so maybe this saves you some time.

- **Ghost inputs, vibration, or a pause menu that closes by itself.** The list of quadblocks near the camera (`0x80096404`) holds 256 entries with no bounds check. Past that, it overwrites the controller data at `0x80096804`.
- **Freeze when replaying a ghost.** `MainDB_GetClipSize` (`0x80034960`) reserves 12 KB per player for clipped geometry, also unchecked. Cid's Test Track needs about 42 KB, and the overflow lands on the ghost recording. We reserve 128 KB.
- **High notes that drop two octaves.** `howl_InstrumentPitch` (`0x8002991C`) overflows 32 bits when vibrato is applied to a pitch above 4096. Multiply only the fractional part, then add the pitch.
- **Parts of the track that disappear.** A quadblock collapsed to a single point close to the camera gets subdivided thousands of times and fills primitive memory. Move hidden objects far away instead of just flattening them.
- **CPU karts sprinting at the finish line.** The path header stores `points - 1`, and the kart goes from the last used point back to the first. The last stored distance must describe *that* jump.
- **"CHECKING..." forever.** After `RefreshCard_SetScreenText(5)`, you must queue a `RefreshCard_NextMemcardAction`, or the memory card state never moves on.
- **The mask grabs you when you reverse over the start line.** The road next to the line must belong to the last checkpoint.
- **Calls that vanish (GCC 12, MIPS).** Passing a fixed function address as an argument to another function made the compiler drop the call. Write the address inside the function instead.

---

## Known limits

- DuckStation with 8 MB of RAM only. Never tested on real hardware, and it is not expected to work.
- Multiplayer has been tested much less than single player. Chocobo and CPU overtaking have not been tested with two or more players.
- There are eight karts per race, as in the original.
- Ghosts can't be saved to the memory card. After a record, RETRY still races against your last ghost.
- Token Adventure can't be saved halfway: only the tokens you've won are kept.
- Cups, the original Adventure mode and Battle are not available.

---

## Credits

**Romhack by Fedecrash02.** Programming and porting by Claude Opus 5.6 (Anthropic).

Without the CTR community and its tools, this wouldn't have been possible:

- [ctr-native](https://github.com/CTR-tools/ctr-native) and [CTR-ModSDK](https://github.com/CTR-tools/CTR-ModSDK): decompiled code and symbols. This hack would not exist without them.
- [CTR-tools](https://github.com/CTR-tools): file formats and documentation.
- [CrashTeamEditor](https://github.com/Blounard/CrashTeamEditor): structure of `.lev` files.
- [CTR Unlimited](https://customteamracing.com/ctr-unlimited/): reserves bar, 16:9 and U-Hard.
- [VGMTrans](https://github.com/vgmtrans/vgmtrans): AKAO format reference.
- Also shoutout to [Custom Team Racing](https://customteamracing.com/), [CTR4EVER](https://ctr4ever.com/) and [Project Saphi](https://www.projectsaphi.com/)

*Crash Team Racing* was created by Naughty Dog. *Chocobo Racing*, *Final Fantasy VII* and *Final Fantasy VIII* were created by Square. This is a free, unofficial fan project, not affiliated with or endorsed by any rights holder. No game disc is included, and you must own the original game. Please don't sell it.

If you enjoyed this, support the actual human people in the CTR community who spend countless hours making romhacks, custom characters and music from scratch.
