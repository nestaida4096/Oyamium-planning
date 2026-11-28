# Benchmark Methodology

## Purpose

Measure Oyamium against a comparable upstream Chromium build and determine whether memory improvements are real, repeatable, and achieved without unacceptable compatibility or stability regressions.

This document defines the measurement protocol. Exact workload URLs and interaction scripts remain a versioned benchmark-suite decision; do not substitute arbitrary live pages and then treat the results as directly comparable.

## Comparison controls

For every paired Chromium/Oyamium comparison, record and hold constant:

- OS edition, release, build number, updates, and kernel where applicable;
- hardware model, CPU, firmware, installed RAM, graphics device, display configuration, and power mode;
- Chromium source revision, resolved DEPS, build toolchain, GN arguments, and build type;
- Oyamium source commit and the corresponding Chromium base revision;
- browser profile state, profile creation procedure, and profile directory location;
- extensions and their versions (use none for the initial baseline);
- exact URLs or local fixture revision, content state, tab order, and interaction script;
- network conditions for any network-dependent workload;
- browser command line, measurement start point, settling period, and sampling interval;
- background applications and whether the machine is otherwise idle.

Use the same physical machine for Windows and Linux where practical. If different machines are required, record the hardware differences and do not present the results as a strict cross-OS comparison.

Run Chromium and Oyamium as separate runs, not simultaneously. Alternate which browser is measured first between repetitions where practical. Reboot before a measurement batch if system state has become inconsistent; use the same reboot policy for both browsers.

## Initial host and software record

Before collecting results, create an environment record containing:

- OS edition/version/build and update level;
- CPU model and logical processor count;
- installed RAM and memory speed if known;
- GPU model, driver version, and dedicated/shared GPU memory;
- storage model, filesystem, free space, and profile location;
- power plan / power mode and whether the device is on AC power;
- browser source commit, build type, GN args, and toolchain versions;
- benchmark-suite commit and fixture revision;
- background software that cannot be closed.

The project currently targets Windows 10/11 and Linux x64, with Ubuntu 26.04.1 LTS as the initial Linux target. Record the exact Windows release used; do not assume all Windows 10/11 releases are interchangeable. Ubuntu 26.04.1 build-host compatibility remains a separate validation item.

## General run protocol

1. Use a dedicated test account or otherwise ensure no personal browsing data is present in the benchmark profile.
2. Create a fresh browser profile for each cold-start repetition. For warm-start and session scenarios, follow the scenario-specific profile instructions.
3. Disable extensions for the initial baseline. Do not disable browser security features, Site Isolation, sandboxing, or normal memory-management behavior.
4. Keep browser window size, display scale, and visible-tab arrangement constant.
5. Wait for the machine to reach a stable idle state before launching. Record unexpected background activity and repeat the run if it materially affects the measurement.
6. Run one browser at a time. Close unrelated applications consistently; do not terminate OS services or manipulate system caches to improve a result.
7. Collect process-tree samples at the intervals defined below. Include all browser child processes, including renderer, GPU, network, and utility processes.
8. Perform five repetitions per scenario and browser for the initial baseline. Report all valid repetitions, median, minimum, and maximum. Explain excluded runs rather than silently discarding them.
9. Use the same measurement tools and collection settings for both browsers on a given OS.
10. Preserve raw samples, environment metadata, browser logs, and the benchmark-suite revision with each result.

A browser-cold start means the browser process was not running and a fresh profile is used. It does **not** mean the operating-system file cache was cleared. Do not label it a system-cold start.

## Scenarios and timing

### 1. Cold browser startup

- Start from a fresh profile and with no browser processes running.
- Launch the browser using the recorded standard command line.
- Record time from launch request to the first usable browser window.
- Record process-tree memory at 1-second intervals for the first 60 seconds.
- Report startup time, peak memory, and memory at 10, 30, and 60 seconds.
- Repeat five times with a newly created profile each time.

### 2. Warm startup and idle

- Use a prepared profile with no extensions and no open tabs other than the startup page.
- Launch the browser and wait five minutes after the window becomes usable.
- Sample process-tree memory once per second for the following 60 seconds.
- Report the median, minimum, maximum, and peak during the sample window.
- Repeat five times. Record whether the profile was reused or reset between repetitions.

### 3. Five-, ten-, and twenty-tab workloads

- Use the versioned benchmark fixture list and scripted navigation sequence.
- Open exactly 5, 10, or 20 tabs, in a fixed order.
- Wait until all pages report navigation completion and then allow a further two-minute settling period.
- Sample memory once per second for 60 seconds.
- Record failed navigations, outstanding loading activity, and pages that changed or blocked scripted content.
- Run each tab-count scenario five times from a reset prepared profile.

The exact page set must cover the intended workload categories without relying on changing page content. Prefer project-controlled local fixtures for deterministic script, image, and document workloads. If external sites are later added, pin the URL list and record retrieval date, locale, consent state, and any unavoidable content variation.

### 4. Mixed workload

The initial mixed workload should include separately identified categories such as media playback, image-heavy content, and script-heavy interaction. The exact fixtures, media duration, resolution, interaction steps, and network source must be committed with the benchmark suite before collecting comparable results.

After the scripted workload reaches its defined steady state, wait two minutes and sample once per second for 60 seconds. Record media playback failures, dropped or stalled content, and script errors as guardrails. Run five repetitions.

### 5. Long-duration session

- Use the same fixed workload and interaction schedule for both browsers.
- Run for 60 minutes in the initial protocol.
- Sample process-tree memory once every 10 seconds.
- Record memory at 0, 5, 15, 30, 45, and 60 minutes, plus the peak.
- Record tab count, navigation failures, crashes, and responsiveness observations.
- Run at least three repetitions initially; increase the count if results vary materially.

### 6. Tab-close memory reclamation

- Start from the prepared 20-tab workload and wait for the two-minute settling period.
- Close the same 15 tabs in the same order, leaving five tabs open.
- Record process-tree memory immediately before closing tabs and at 10, 30, 60, and 120 seconds after the final close.
- Record whether renderer processes exit or are reused; do not require immediate OS memory reclamation as a pass condition.
- Run five repetitions.

## Metrics

### Primary metric

Total browser process-tree memory, with the accounting method explicitly stated. Include all browser-owned child processes and avoid counting unrelated processes. Record the process identifiers and parent/child relationships at each sample so that process exits and newly spawned children are handled correctly.

### Supporting metrics

- Per-process private memory / private commit.
- Working set / resident memory.
- Proportional Set Size (PSS) on Linux where available.
- Peak process-tree memory during each scenario.
- Memory after tab close and after each defined settling interval.
- GPU memory, reported separately from system RAM.
- Startup time and page-load / interaction responsiveness as guardrails.

Do not add RSS values blindly when shared pages may be counted in multiple processes. On Linux, report process-tree PSS alongside RSS; aggregate PSS is the preferred process-tree comparison metric when available. On Windows, report process-tree private bytes / commit and working set separately. Do not equate Windows working set, Windows private commit, Linux RSS, and Linux PSS, or combine unlike metrics into one ratio.

Document the exact collection tool, command, permissions, sampling overhead, and any processes that could not be attributed reliably. If a process exits between samples, retain the observed sample and record the lifecycle event.

## Ratio and target

For a given scenario, OS, and consistent metric:

`RAM ratio = Oyamium memory / Chromium memory × 100%`

The aspirational target is **50% or less**. Report each scenario independently; do not hide scenarios that miss the target behind an overall average. Compare medians and include the observed range and repetition count.

Do not compare Windows metrics directly with Linux metrics as if they were the same measurement. Cross-platform results should be presented in separate tables.

## Result record template

- Date and environment:
- OS/build:
- Hardware:
- Power mode and background activity:
- Upstream Chromium revision:
- Oyamium commit and Chromium base revision:
- Build type and GN arguments:
- Benchmark-suite / fixture revision:
- Scenario and repetition number:
- Profile state:
- Metric and collection tool/version:
- Sample interval and settling period:
- Chromium median / minimum / maximum / peak:
- Oyamium median / minimum / maximum / peak:
- Ratio for the same metric:
- Startup / responsiveness observations:
- Crashes, page errors, or functional deviations:
- Deviations and limitations:

## Guardrails

A memory reduction is not accepted if it depends on disabling security protections, breaking browser features, discarding user data, or causing unacceptable responsiveness or stability regressions.

A result is not considered reproducible if its browser revision, build configuration, workload revision, environment, or collection method is missing. Keep raw measurement data; summary statistics alone are insufficient for review.

## Open benchmark-suite decisions

The following must be decided and versioned before the first comparable baseline run:

- exact local fixture pages and their content;
- external-site inclusion, if any, and the pinned URL list;
- navigation and interaction automation mechanism;
- Windows and Linux process-tree collection scripts;
- machine(s) used for the official baseline.

Do not claim that Stage 0 baseline measurement is complete until these decisions are recorded and at least one valid baseline dataset exists for each supported initial platform.
