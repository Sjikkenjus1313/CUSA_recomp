# Cruis'n USA Recompiled — Development update, December 9, 2026

## From playable prototype to public alpha preparation

Since the November 29 update, the project has moved from a diagnostic racing build to privately tested native Windows and Linux builds. The original game experience is the priority for the first public preview, rather than new graphics or gameplay features.

### What has been accomplished

- **Native desktop gameplay:** Windows and Linux development builds have been tested with racing, the original music and sound effects, camera and radio controls, display options and save/reload.
- **Career and progression:** A complete Easy tour, the final Washington DC race, credits, return to the menu and the awarded secret blue car have been tested. Medium difficulty and manual gear changes have also been exercised; full higher-difficulty and unlock coverage is still pending.
- **Persistent saves and controls:** Game Pak save/load, multiple save profiles and a no-save option have been exercised. Xbox-style analog controller controls were tested on Windows, including steering, acceleration, braking, camera, radio and gears. Linux keyboard testing passed; native Linux controller coverage remains to be expanded.
- **Graphics and performance:** The Golden Gate bridge, Nintendo logo seam, countdown timer, Blackwood Forest slowdown and finish-line animation defects were addressed in tested scenarios. The Windows build now runs without the severe earlier console-logging slowdown. Brief Windows stutters near race start, results and high-score entry remain known issues; Linux was smoother in the maintainer's tested environment.

### Reconstruction and verification milestones

| Milestone | Latest verified result |
| --- | --- |
| Function reconstruction (100E5C3C9 V2) | 1,332/1,332 exact function artifacts; zero changed or missing |
| Full private source assembly (100E5C3D) | 117/117 exact source-file hashes |
| Archive-free local assembly (100E5C4A) | 117/117 exact files without opening the private reference ZIP |
| Linux build dependency audit (100E5C4B) | 30/30 identical preprocessed translation units with 13 historical copies removed (about 2.02 MB) |
| Restricted baseline assembly (100E5C4F) | 104/104 exact files; 1,332 functions; 6,312/6,312 scaffold positions; zero unresolved gaps |

The reconstruction results are based on private SHA-256 reference comparisons and local test reports. They demonstrate exact matching to the development baseline, not independent ROM-only regeneration, complete runtime equivalence, or redistribution clearance. The Linux dependency audit verifies preprocessing, not a newly compiled release binary.

### What is happening now

The project is in Stage 100E5C4G (generator consolidation). The goal is to replace the long series of development recovery scripts with a single automated, reproducible local generation and build workflow.

The scaffold provenance audit identified 48 historical recipes that supplied scaffold lines out of 402 scanned. We are now testing whether a restricted set of those 48 recipes, 80 supporting files and verified generation outputs can reproduce the 104-file baseline. This is an 88% reduction in the candidate recipe inventory for scaffold assembly, pending the consolidated replay test. Upstream generation dependencies are separate and still need to be consolidated.

Next steps:

1. Verify the consolidated inputs and eliminate dependencies on previously generated game source trees in a clean regeneration environment.
2. Automate Windows and Linux builds, then compare behavior with the previously tested native builds.
3. Provide a simple setup/launcher that validates a compatible, legally obtained user-supplied ROM and generates the required game code locally, without requiring the player to configure a development environment manually.
4. Complete regression tests, source provenance, third-party license compliance, documentation and distribution review.

## When can the community start testing?

**v0.1.0 Alpha — tentative target: early 2027, with January 2027 as a provisional planning window.** This is an estimate for planning, not a promised release date. Public testing will open only once a clean end-to-end installation, Windows/Linux smoke tests and the distribution review have passed. If any of those gates uncover significant issues, the target will move.

The initial alpha is intended to be a basic, playable version of the original N64 experience on Windows x64 and Linux. macOS is a later target requiring community testing and platform validation. Steam Deck compatibility is not yet confirmed. Widescreen, higher frame rates, enhanced graphics and other quality-of-life features are planned for later releases.

When the alpha is available, feedback will be especially welcome on:
- Full tours on all difficulty levels, secret cars and unlocks.
- All six career slots per save device, persistence, reloads and no-save behavior.
- Keyboard/controller compatibility, audio, graphics, timing and performance.
- Installation on different Windows and Linux systems, plus crashes and reproducible gameplay bugs.

A compatible ROM must be supplied by the player; the release is not intended to include ROMs or extracted commercial game assets. The local-generation approach, retained supporting code and all distribution materials remain subject to provenance and licensing review. No alpha download is available yet.

Thank you to everyone following the project. The original game is already playable in private native builds; the focus now is making that experience reproducible, accessible and suitable for community testing.

See the [release and enhancement roadmap](../CRUISN_USA_ROADMAP.md) for longer-term plans.
