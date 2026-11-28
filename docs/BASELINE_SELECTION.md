# Chromium Baseline Selection

## Decision status

Status: **Source revision pinned; cross-platform build validation pending**

As of 2026-11-28, Google's Chrome Releases announcement identifies desktop Stable 158.0.8127.88 for Linux and 158.0.8127.88/.89 for Windows/macOS. The corresponding Chromium source tag resolves to the following exact source commit.

Pinned source:
- Tag: `158.0.8127.88`
- Commit: `0cefb18236a23db1ebb6b2bc040fbbaf8cbe759e`
- Tree: `2c650cb28aee97d93546ae6246b49baad9480427`
- Chromium branch family: `refs/branch-heads/8127_36`
- Source tag: https://chromium.googlesource.com/chromium/src/+/refs/tags/158.0.8127.88

Use this exact source commit for both Windows and Linux baseline builds. Do not independently resolve a moving branch name on each platform.

Official release references:
- Chrome Releases, November 23, 2026 Stable Channel Update for Desktop: https://chromereleases.googleblog.com/2026/11/stable-channel-update-for-desktop.html
- Chrome Releases, November 2026 archive: https://chromereleases.googleblog.com/2026/11/

## What remains before baseline is build-verified

The source revision is now pinned, but the baseline is not yet build-verified:

1. Check out the exact tag/commit above using Chromium's `fetch` / `gclient` workflow.
2. Confirm that the same source revision builds on Windows and Ubuntu 26.04.1 LTS.
3. Record the resolved DEPS dependencies, toolchain versions, GN arguments, and build outputs.
4. Use identical source and GN configuration intent on both platforms, documenting unavoidable platform-specific arguments.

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

The Linux target distribution is selected. Ubuntu 26.04.1 build compatibility remains unverified. The exact Chromium source commit is pinned above.
