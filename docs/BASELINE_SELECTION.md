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

## Linux build environment

Initial Linux target: **Ubuntu 26.04.1 LTS (x86-64)**.

Ubuntu 26.04.1 LTS was released on 2026-08-27. It is the current point release of the 26.04 LTS series and has standard support through May 2031.

Official references:
- Ubuntu release list: https://wiki.ubuntu.com/Releases
- Ubuntu 26.04.1 LTS announcement: https://lists.ubuntu.com/archives/ubuntu-announce/2026-August/000326.html

### Compatibility caveat

The current Chromium Linux build instructions state that Chromium's build infrastructure runs Ubuntu 22.04. They do not establish that Ubuntu 26.04.1 is an officially validated build host. Therefore:

- Ubuntu 26.04.1 is Oyamium's intended Linux development/test target.
- Build compatibility must be demonstrated before claiming support.
- If the toolchain or system-library changes in 26.04.1 block a reproducible build, investigate a pinned container/VM environment rather than silently changing the baseline OS.
- Record the exact image, package versions, kernel, compiler/toolchain, and build arguments.

Chromium Linux build requirements currently list x86-64, at least 8 GB RAM (more than 16 GB recommended), at least 100 GB free disk, Git, and Python 3.9+. Treat these as upstream minimum guidance, not a sufficient Oyamium hardware recommendation.

## Open environment decision

The Linux target distribution is selected. The exact Chromium source commit and Ubuntu 26.04.1 build compatibility remain unverified.
