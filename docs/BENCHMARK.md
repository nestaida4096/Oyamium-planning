# Benchmark Methodology

## Purpose

Measure Oyamium against a comparable upstream Chromium build and determine whether memory improvements are real, repeatable, and achieved without unacceptable compatibility or stability regressions.

## Comparison controls

For every comparison, record and hold constant:

- OS edition/version and updates;
- hardware, firmware, RAM capacity, and graphics device;
- Chromium revision and build configuration;
- browser profile state;
- extensions and their versions;
- URLs, content state, tab count, and interaction sequence;
- network conditions where page content depends on the network;
- measurement start point, warm-up, and sampling interval.

Run multiple repetitions and report median and range (or percentiles), not only a single best run.

## Scenarios

1. Cold browser startup with a clean profile.
2. Warm startup and idle after a fixed settling period.
3. Five representative tabs.
4. Ten representative tabs.
5. Twenty representative tabs.
6. Mixed workload with media, image-heavy pages, and script-heavy pages.
7. Long-duration session.
8. Close tabs and observe memory reclamation and stability.

The exact URLs and interaction scripts must be versioned with the benchmark suite. Avoid relying on volatile live content where a stable fixture is possible.

## Metrics

### Primary metric

Total browser process-tree memory, with the accounting method explicitly stated.

### Supporting metrics

- Per-process private memory.
- Working set / resident memory.
- Proportional Set Size (PSS) on Linux where available.
- Peak memory during each scenario.
- Memory after tab close and after a defined settling interval.
- GPU memory, reported separately.
- Startup time and page-load responsiveness as guardrails.

Do not add RSS values blindly when shared pages may be counted in multiple processes. On Linux, report PSS alongside RSS. On Windows, report the selected process working-set and private-commit metrics separately and explain their semantics. Do not combine unlike metrics into a single ratio.

## Ratio and target

For a given scenario and a consistent metric:

`RAM ratio = Oyamium memory / Chromium memory × 100%`

The aspirational target is **50% or less**. Report each scenario independently; do not hide scenarios that miss the target behind an overall average.

## Result record template

- Date and environment:
- OS/build:
- Hardware:
- Upstream Chromium revision:
- Oyamium commit:
- Scenario:
- Repetitions:
- Metric and collection tool:
- Chromium median / range:
- Oyamium median / range:
- Ratio:
- Responsiveness/stability observations:
- Deviations and limitations:

## Guardrails

A memory reduction is not accepted if it depends on disabling security protections, breaking browser features, discarding user data, or causing unacceptable responsiveness or stability regressions.
