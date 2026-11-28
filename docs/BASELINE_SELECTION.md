# Chromium Baseline Selection

## Decision status

Status: **Candidate selected; exact source revision not pinned**

As of 2026-11-28, the Chrome Releases announcements identify the 158.0.8127.88 desktop Stable release for Linux on 2026-11-23. The same release announcement lists Windows and macOS builds as 158.0.8127.88/.89. A 159.0.8154.33/.34 early Stable announcement dated 2026-11-24 is specifically for Windows and macOS, while the November 24 Beta announcement lists 159 for Windows, macOS, and Linux.

For a cross-platform baseline, use **Chromium milestone 158 / branch family 8127 as the current candidate**, rather than mixing platform builds from different milestones.

Official release references:
- Chrome Releases, November 23, 2026 Stable Channel Update for Desktop: https://chromereleases.googleblog.com/2026/11/stable-channel-update-for-desktop.html
- Chrome Releases, November 2026 archive: https://chromereleases.googleblog.com/2026/11/

## What remains before pinning

The Chrome product version is not itself an exact Chromium source revision. Before treating the baseline as pinned:

1. Resolve the corresponding Chromium branch-head commit and exact source revision.
2. Confirm that the same source revision builds on both Windows and Linux.
3. Record the source commit hash, branch/tag reference, DEPS state, and build arguments.
4. Use that identical source revision for both platform baselines.

Do not infer an exact Chromium commit hash from the Chrome version number.

## Build documentation

Use the official Chromium build instructions as the source of truth; requirements change over time:
- Windows: https://chromium.googlesource.com/chromium/src/+/main/docs/windows_build_instructions.md
- Linux: https://chromium.googlesource.com/chromium/src/+/main/docs/linux/build_instructions.md

## Open environment decision

The Linux distribution/version for the initial supported build has not yet been selected. Do not finalize Linux prerequisites or claim Linux build support until that environment is specified and tested.
