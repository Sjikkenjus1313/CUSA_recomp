# Cruis'n USA Recompiled — Road to V1.0

**Development update — November 29, 2026**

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
- 98: Source inventory and consolidation, native initialization in place of debugger startup, controller visibility and input audit.
- 99: Native audio and persistent saves, settings and controls.
- 100: Cross-platform builds and first native Windows executable.
- 101: Release-candidate testing and corrections.
- 102: Public V1.0 only after validation and licensing gates.

Stage numbers are working milestones, not a fixed schedule.
