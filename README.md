# Cruis'n USA (N64) — Decompilation & Native PC Port Workspace

Work-in-progress decompilation and static recompilation workspace for *Cruis'n USA* (N64).

10 November 2026 update: Just wanted to let everyone know there is still progress. 
Just got an eureka moment when the rom finally started and could actually read what's on the display. 
Hope to share some more positive news soon. Stay tuned!

11 November 2026 update: Again some improvements with the menu. Though far from perfect, I now can get so far until the game starts. 

13 November 2026 update: Some breakthroughs. The game runs! and some graphical improvements. The cars looks better. 
It crashes halfway the first level I think. Please check the video for the progress.
I dropped the video file in Github so that you can have a peak: Recording 2026-11-13 083442.mp4


## Latest development update

**9 December 2026 — Native builds working; preparing v0.1.0 Alpha**

The original game is now playable in privately tested native Windows and Linux builds, including original music and sound effects, persistent saves, career progression and controls. An Easy tour has been completed, including the credits and secret blue car unlock.

All **1,332 tracked function artifacts** and **104/104 reduced-baseline source files** now match the private reference exactly. The Linux build dependency audit also passed for all 30 translation units, allowing 13 historical source copies to be excluded from that configuration.

We are currently consolidating the ROM-generation tools into a reproducible workflow, followed by automated builds, installation and regression testing, and licensing/provenance review.

**Public testing:** v0.1.0 Alpha is planned for Windows x64 and Linux, with **January 2027 as a provisional planning window** (early 2027), not a confirmed release date. macOS will follow subject to platform validation. Players will need their own legally obtained compatible ROM; no public alpha download is available yet.

Read the [full December 9 development update](docs/development-update-2026-12-09.md) and [updated release roadmap](CRUISN_USA_ROADMAP.md) for milestones, remaining release gates, known limitations and planned community testing.


**29 November 2026 — Road to V1.0:** Multi-race gameplay, recovered original music and sound effects, bridge/logo/timer fixes, an FPS overlay and the startup-beep correction are working in tested scenarios. Stage 97 completed its diagnostic game-loop run; standalone packaging, persistent saves, controller testing and further compatibility work remain. See the [release and enhancement roadmap](CRUISN_USA_ROADMAP.md) for the planned Windows/Linux/macOS builds and optional widescreen, higher FPS, graphics and audio features.


**25 November 2026:** The experimental native PC build has progressed into racing gameplay. Audio research has identified 173 original SSEQ records and exercised the recompiled synthesizer's allocation path through 37 allocations in detached-memory tests. Original sound-manager initialization and game-controlled audio remain incomplete. See the [detailed development update](docs/development-update-2026-11-25.md) for verified results, limitations and next milestones.

## Progress
- Initial ROM split configured via `splat.yaml`
- `src/1F7B0.c` (`func_8001EBB0`): 100% matched (`IDO 5.3`, `-O2 -mips2 -g3`)

## Setup
Place a legally obtained US copy of the ROM named `baserom.z64` in the repository root.
