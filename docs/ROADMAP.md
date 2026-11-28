# Oyamium Roadmap

## Project goals

- Primary metric: total browser RAM usage.
- Initial platforms: Windows 10/11 and Linux x64.
- Preserve Chromium's UI, web compatibility, security model, and core browser capabilities.
- Aspirational target: at most 50% of comparable Chromium RAM usage in explicitly defined scenarios. This target must be evaluated per scenario and is not guaranteed for every site or workload.

## Stage 0 — Baseline research and measurement

Status: **In progress**

- [x] Create the dedicated Stage 0 branch (`feature/stage-00-baseline-research`).
- [x] Select and pin an exact upstream Chromium source revision: tag `158.0.8127.88`, commit `0cefb18236a23db1ebb6b2bc040fbbaf8cbe759e`; verify the same commit and its `chrome/VERSION` / `DEPS` files through the `chromium/chromium` GitHub mirror (full dependency checkout and builds remain unverified).
- [x] Select initial Linux target: Ubuntu 26.04.1 LTS (build compatibility still requires validation).
- [ ] Record supported OS versions and build prerequisites.
- [ ] Define reproducible benchmark hardware and software conditions.
- [x] Define scenario timing, settling periods, sampling intervals, repetitions, and tab-close reclamation observations in `docs/BENCHMARK.md`.
- [ ] Finalize and version the exact benchmark fixtures, URLs, and interaction scripts for cold-start, idle, 5-tab, 10-tab, 20-tab, mixed-workload, and long-duration scenarios.
- [ ] Implement or select process-tree memory collection for Windows and Linux.
- [ ] Record baseline results before making optimization changes.
- [ ] Document known measurement limitations, including shared-memory accounting.
- [x] Add a lightweight GitHub Actions repository-validation workflow and document CI constraints (`docs/CI_STRATEGY.md`).
- [x] Verify the initial `Repository validation` workflow run: required-document and pinned-Chromium-revision checks passed.

Exit criteria:
- A reproducible baseline procedure exists for both platforms.
- Baseline data can be collected and compared without changing Chromium behavior.

## Stage 1 — Reproducible Chromium builds

Status: **Not started**

- [ ] Build the pinned upstream revision on Windows.
- [ ] Build the same revision on Linux.
- [ ] Verify startup, navigation, rendering, downloads, profiles, and developer tools.
- [ ] Record build configuration and artifact provenance.

Exit criteria:
- Both platforms produce runnable, reproducible baseline builds.

## Stage 2 — Memory profiling and bottleneck analysis

Status: **Not started**

- [ ] Profile Browser, Renderer, GPU, Network Service, and utility processes.
- [ ] Analyze Blink, V8, Skia, image, and code caches.
- [ ] Distinguish private memory, proportional/shared memory, and GPU memory.
- [ ] Identify high-cost workloads and confirm findings with repeatable traces.

Exit criteria:
- Every proposed optimization is linked to measured evidence and an expected measurable effect.

## Stage 3 — Targeted memory optimization

Status: **Not started**

- [ ] Evaluate cache budgets and eviction behavior.
- [ ] Evaluate memory allocation and fragmentation.
- [ ] Evaluate background-tab resource policies while preserving correct tab restoration.
- [ ] Evaluate process lifecycle and reuse without weakening site isolation.
- [ ] Evaluate duplicate data and avoidable copies across process boundaries.
- [ ] Add regression tests for each accepted optimization.

Exit criteria:
- Each change has before/after measurements, compatibility tests, and security review.

## Stage 4 — Cross-platform integration and regression testing

Status: **Not started**

- [ ] Run the complete benchmark suite on Windows and Linux.
- [ ] Test stability, long sessions, tab restoration, and memory recovery.
- [ ] Verify web compatibility and extension behavior.
- [ ] Investigate platform-specific regressions.

Exit criteria:
- No unresolved critical compatibility, security, or stability regressions.

## Stage 5 — Release preparation

Status: **Not started**

- [ ] Publish reproducible build instructions.
- [ ] Document measured performance honestly, including workloads that do not meet the target.
- [ ] Prepare packaging and update strategy.
- [ ] Review licensing, notices, and Chromium branding requirements.
- [ ] Define release support policy.

Exit criteria:
- Release artifacts and documentation are reproducible and the benchmark claims are supported by published results.

## Branching and change policy

- Keep `main` as the stable integration branch.
- Develop each stage or focused task on a dedicated branch.
- Do not force-push shared branches.
- Do not merge unverified performance changes.
- GitHub Actions is approved for this public repository. Use standard GitHub-hosted runners for lightweight CI, source checks, and supported build/test jobs.
- Do not assume standard runners can complete a full Chromium build; validate runner RAM, disk, execution-time, and artifact constraints before designing that workflow.
- Do not use larger paid runners or introduce paid external infrastructure without a separate explicit decision.
