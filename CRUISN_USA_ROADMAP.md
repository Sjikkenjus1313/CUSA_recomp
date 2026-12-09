# Cruis'n USA Recompiled — Road to V1.0

**Development update — December 9, 2026**

Private Windows and Linux native builds are playable in tested scenarios, with original audio, persistent saves and controls. All 1,332 tracked function artifacts and all 104 files in the reduced source baseline now match the frozen reference hashes. The Linux preprocessing audit verified that 13 historical source copies can be excluded from that build configuration.

Current focus: consolidate the ROM-based generation process, remove dependencies on historical generated sources, automate desktop builds and prepare an easy installation workflow. See the [December 9 development report](docs/development-update-2026-12-09.md) for achievements, limitations and tester priorities.

## v0.1.0 Alpha — first community preview

- Initial targets: Windows x64 and Linux. macOS follows when platform validation and community testing are available.
- Original N64 experience first; optional enhancements are deferred.
- Local generation from a compatible, legally obtained user-supplied ROM; no ROM or extracted commercial assets bundled.
- Release gates: clean reproducible generation, automated compilation, regression and installation tests, and source provenance/licensing/distribution review.
- **Tentative planning window: January 2027 (early 2027).** No confirmed release date or public alpha download yet; timing depends on the release gates.

## Previous milestone — November 29, 2026

The experimental native build now runs multi-race gameplay with original music and sound effects. The Golden Gate bridge defect, Nintendo logo seam and frozen countdown timer have been addressed in tested scenarios. The startup beep is gone in the latest listening test. An FPS overlay is working (roughly 25–29 FPS observed during racing).

Stage 97 completed a 12,000-frame diagnostic run with 10,866 audio blocks, 605 natural sound requests and no dropped PCM frames. The temporary browser receiver recorded one underrun. This is a development milestone, not a complete compatibility test or a public executable release.

## V1.0 — Original experience
- Consolidate tested patches into maintainable source; remove runtime dependence on Python, GDB, historical test logs, diagnostic limits and browser audio relay.
- Native audio; persistent Game Pak save/load and original selection menu; configurable keyboard and controller support, including analog Xbox Elite testing.
- Windowed/fullscreen, original 4:3 aspect, optional FPS counter, volume controls and persistent settings.
- Verify all tracks and modes, timing, retries, saves and long sessions; investigate intermittent framebuffer dependency.
- One shared C++ codebase, CMake build and automated platform matrix. Target Windows x64 executable, native Linux (Steam Deck testing where available), macOS Apple Silicon and Intel subject to testing.
- Publish build instructions, known issues, credits, licenses and checksums after provenance and redistribution review. A public preview may precede stable V1.0.

## Enhancement roadmap
Version targets are proposals, not commitments. Enhancements remain optional, with a preserved original N64 preset.

| Category | Feature | Target |
|---|---|---|
| Screen | Windowed, fullscreen, true N64 4:3 | 1.0 |
| Screen | True 16:9 widescreen and 21:9/32:9 ultrawide, without stretching | 1.1 |
| Frame rate | Original N64 cadence (reference measured) | 1.0 |
| Frame rate | 60 FPS with unchanged gameplay speed | 1.1 |
| Frame rate | 100 FPS, hardware dependent | 1.2 |
| Input | Original timing or reduced latency (zero physical latency is impossible) | 1.0/1.1 |
| Graphics | Original N64 graphics | 1.0 |
| Graphics | HD PNG texture injection, modding framework | 1.2 |
| Graphics | Modern materials, optional high-polygon models | 1.3+ |
| Graphics | Custom dynamic lighting, realistic shadows | 1.3+ |
| Graphics | Optional ray tracing and path tracing, subject to renderer and hardware feasibility | 2.x |
| Audio | Original N64 audio; music and effects volume | 1.0 |
| Audio | Soundtrack playlist, skip, shuffle, repeat, using the player's ROM | 1.2 |
| Audio | Spatial/directional 3D audio and optional modern sound design | 1.3+ |

A clean settings menu will allow independent choices for display, frame rate, input, rendering, textures/models and audio. The original experience remains available. A GPU renderer (including investigation of RT64) may enable future enhancements; no ray tracing or 60/100 FPS support is claimed today.

## ROM and distribution
Current development pin: Cruis'n USA (USA) (Rev 2), V1.2, big-endian .z64, SHA-256:
`86db95f334c54fd900db7dce9a2f5880e933cc3650e4e4ebfc2def0f4bcd59c6`.

Players must supply their own legally obtained compatible ROM. No ROM, extracted commercial assets, or captures will be bundled in new release packages. Recompiled code and binaries require their own provenance/rights review; local ROM-derived generation may be required. Review all third-party licenses (including N64Recomp, SDL and Mupen64Plus RSP HLE) before release. This is an unofficial fan project.

## Next development stages
| Stage | Objective | Status (December 9) |
| --- | --- | --- |
| 98–99 | Native initialization, audio, saves, controls and runtime testing | Completed in tested scenarios |
| 100A–D | Private Windows and Linux native builds | Tested |
| 100E5C3 | Function reconstruction and private source assembly | Complete: 1,332 functions and 117 source files |
| 100E5C4A–F | Archive-free local assembly, Linux dependency audit and restricted baseline recovery | Complete: 104/104 reduced baseline files |
| 100E5C4G+ | Consolidated generator inputs and independent clean regeneration | In progress |
| 100E6 | Automated Windows/Linux compilation and regression testing | Pending |
| 100E7 | Simple installation/launcher and ROM validation | Pending |
| 100E8 | Licensing, provenance, source/build documentation | Pending |
| 100E9 | Final distribution review and v0.1.0 Alpha | Pending |
| 101+ | Community feedback, corrections and optional enhancements toward V1.0 | Planned |

Stage numbers are working milestones, not a fixed schedule. Source hash equality does not establish independent regeneration, complete gameplay equivalence or licensing clearance. Stable V1.0 follows alpha feedback and broader validation.
