# Oyamium

Oyamium is a Chromium-based browser project focused on reducing memory usage while preserving Chromium's familiar user interface, web compatibility, and core browser capabilities.

## Initial targets

- **Priority:** Reduce total browser RAM usage.
- **Platforms:** Windows and Linux (x64 initially).
- **Rendering and JavaScript:** Retain Chromium's Blink and V8 foundations.
- **Compatibility:** Preserve web-platform behavior, site isolation, and extension compatibility wherever possible.
- **Approach:** Measure first, identify bottlenecks, make narrowly scoped optimizations, and verify regressions.

The long-term target is to use no more than 50% of the RAM used by a comparable Chromium build in defined benchmark scenarios. This is an aspirational target, not a current result or a universal guarantee.

## Development principles

1. Do not remove browser features or simplify the UI merely to reduce memory.
2. Do not disable security boundaries, including Site Isolation, as a performance shortcut.
3. Compare against a pinned Chromium revision under identical hardware, OS, sites, tabs, extensions, and measurement conditions.
4. Track total process memory and avoid double-counting shared memory.
5. Keep Oyamium-specific changes reviewable and separate from upstream Chromium changes.
6. Validate Windows and Linux independently.
7. GitHub Actions is approved for this public repository. Prefer standard GitHub-hosted runners for lightweight CI and reproducible checks; validate resource limits before attempting full Chromium builds. Do not introduce paid larger runners or external infrastructure without a separate decision.

## Repository layout

- `docs/ROADMAP.md` — project stages and progress.
- `docs/ARCHITECTURE.md` — architectural constraints and change boundaries.
- `docs/BENCHMARK.md` — benchmark methodology.
- `docs/MEMORY_OPTIMIZATION.md` — optimization areas and acceptance criteria.

## Status

The repository is in **Stage 0: baseline research and measurement design**. No performance improvement has yet been demonstrated.
