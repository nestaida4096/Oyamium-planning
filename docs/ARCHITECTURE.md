# Architecture

## Foundation

Oyamium is based on upstream Chromium. The initial strategy is to preserve the existing multi-process architecture and browser behavior, then optimize only measured bottlenecks.

Core upstream components expected to remain:

- Blink — web rendering engine.
- V8 — JavaScript and WebAssembly engine.
- Skia — 2D graphics.
- Chromium Browser, Renderer, GPU, Network Service, and utility processes.
- Chromium's security boundaries and Site Isolation model.

## Platform targets

Initial targets are Windows 10/11 x64 and Linux x64. Platform-specific changes must be isolated where practical and tested on each supported OS.

## Change boundaries

Prefer small, reviewable patches grouped by concern:

- memory accounting and diagnostics;
- allocator and memory lifecycle;
- cache budgets and eviction;
- background-tab resource management;
- process lifecycle and reuse;
- avoidable data copies and IPC payload handling;
- GPU resource lifetime.

Do not assume that reducing process count reduces total memory. Process sharing can affect security isolation, reliability, and fault containment. Any process-model change requires explicit security analysis and compatibility testing.

## Compatibility requirements

Optimization must not intentionally remove or weaken:

- web standards behavior;
- same-origin protections and Site Isolation;
- browser UI and normal navigation workflows;
- profile, cookie, history, and permission behavior;
- downloads and developer tools;
- extension APIs and extension processes, to the extent supported by the selected Chromium revision.

Chromium-branded Google services or proprietary integrations are not automatically part of the open-source Chromium baseline. The exact compatibility scope must be documented before release claims are made.

## Upstream maintenance

- Pin an upstream Chromium revision for each development milestone.
- Keep local patches separate and documented.
- Record the upstream revision associated with every benchmark.
- Rebase or port changes deliberately; do not silently mix upstream updates with optimization changes.
- Preserve required third-party notices and licenses.
