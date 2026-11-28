# Chromium Baseline Selection

## Decision status

Status: **Source revision pinned and GitHub mirror verified; cross-platform build validation pending**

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

## GitHub mirror verification

The public GitHub repository `chromium/chromium` was checked at the exact pinned commit `0cefb18236a23db1ebb6b2bc040fbbaf8cbe759e`.

The following files were successfully retrieved from GitHub using that commit SHA as the ref:

| File | Verified content | Git blob SHA |
|---|---|---|
| `README.md` | Chromium repository README | `1235e23178f9686e9592332c72bd7a976a399bfc` |
| `chrome/VERSION` | `158.0.8127.88` | `5829a57ae50d0f799bf3f5e4aa7c677bd791c9fa` |
| `DEPS` | Dependency manifest at the pinned source revision | `b35a8409181b8861279ee465e6084c459ecc1c45` |
| `docs/get_the_code.md` | Official checkout guidance | `20b2a02413814b54bfa7f80cb68d82daeee3d74d` |
| `docs/linux/build_instructions.md` | Linux build instructions at the pinned revision | `c444bd1fc095db30d2d162f02a36ab3ff9e1ee2a` |
| `docs/windows_build_instructions.md` | Windows build instructions at the pinned revision | `224fe5df98bcdb612e1682791957327ea06b5b8a` |

This confirms that the GitHub mirror exposes the selected commit and key source metadata. The version file agrees with the selected tag.

**Important:** GitHub's mirror is useful for browsing, reviewing, and referring to immutable source files. It does not replace Chromium's dependency-aware checkout process. The README and build documentation direct developers to Chromium's `fetch` / `gclient` workflow rather than treating a plain `git clone` as a complete checkout.

## Dependency and source acquisition model

At the pinned revision, the root `DEPS` file is managed by `gclient`. It records dependency repositories and revisions and includes CIPD package configuration. The manifest identifies Chromium-hosted Git mirrors for many dependencies, alongside other declared dependency sources.

Therefore, the intended source acquisition procedure is:

1. Install and pin/review a `depot_tools` version suitable for this Chromium revision.
2. Use Chromium's `fetch` workflow to create the checkout configuration and source tree.
3. Select the exact pinned Chromium commit in the resulting `src` checkout.
4. Use `gclient sync` to resolve the dependency revisions declared by that checkout's `DEPS` file and the selected platform/configuration.
5. Record the resolved dependency revisions, CIPD package versions, checkout variables, and hook results.
6. Generate and record GN arguments before compiling.

Do not manually replace the dependency graph with ad hoc GitHub clones. Do not use the moving `main` branch's `DEPS` as a substitute for the pinned revision's manifest.

The pinned `DEPS` defaults `checkout_configuration` to `default`; it also defines optional platform and test-data checkouts. The actual resolved set depends on host platform, `.gclient` custom variables, and the selected checkout configuration. Record those settings instead of assuming every checkout contains the same dependencies.

Official dependency documentation:
- https://github.com/chromium/chromium/blob/main/docs/dependencies.md

## What remains before baseline is build-verified

The source revision and GitHub mirror are verified, but the baseline is not yet build-verified:

1. Reproduce the checkout using Chromium's `fetch` / `gclient` workflow from the pinned source revision.
2. Confirm that the same source revision builds on Windows and Ubuntu 26.04.1 LTS.
3. Record the resolved DEPS dependencies, CIPD packages, toolchain versions, GN arguments, and build outputs.
4. Use identical source and GN configuration intent on both platforms, documenting unavoidable platform-specific arguments.
5. Verify startup and core browser functionality before collecting memory baseline measurements.

## Build documentation at the pinned source revision

Use the build instructions at the pinned commit as the first reference for this baseline, and consult current upstream documentation when investigating changes:

- Windows (pinned revision): https://github.com/chromium/chromium/blob/0cefb18236a23db1ebb6b2bc040fbbaf8cbe759e/docs/windows_build_instructions.md
- Linux (pinned revision): https://github.com/chromium/chromium/blob/0cefb18236a23db1ebb6b2bc040fbbaf8cbe759e/docs/linux/build_instructions.md
- Get the code (pinned revision): https://github.com/chromium/chromium/blob/0cefb18236a23db1ebb6b2bc040fbbaf8cbe759e/docs/get_the_code.md
- Dependency management: https://github.com/chromium/chromium/blob/0cefb18236a23db1ebb6b2bc040fbbaf8cbe759e/docs/dependencies.md

### Pinned-revision host requirements

The pinned Windows build instructions specify:
- x86-64 and Windows 10 or newer;
- at least 8 GB RAM, with more than 16 GB highly recommended;
- at least 100 GB free disk space on NTFS;
- Visual Studio 2026 (18.0.0 or newer), with the required C++ workload/components;
- the Windows 11 SDK and debugging tools versions listed in that pinned document.

The pinned Linux build instructions specify:
- x86-64;
- at least 8 GB RAM, with more than 16 GB highly recommended;
- at least 100 GB free disk space;
- Git and Python 3.9+;
- Clang and libc++ as the officially supported compiler/STL toolchain;
- Chromium's documented Linux build infrastructure is based on Ubuntu 22.04.

These are upstream requirements for this source revision, not a claim that Oyamium's target hosts have already passed a build.

## Linux build environment

Initial Linux target: **Ubuntu 26.04.1 LTS (x86-64)**.

Ubuntu 26.04.1 LTS was released on 2026-08-27. It is the current point release of the 26.04 LTS series and has standard support through May 2031.

Official references:
- Ubuntu release list: https://wiki.ubuntu.com/Releases
- Ubuntu 26.04.1 LTS announcement: https://lists.ubuntu.com/archives/ubuntu-announce/2026-August/000326.html

### Compatibility caveat

The pinned Chromium Linux build instructions state that Chromium's build infrastructure runs Ubuntu 22.04. They do not establish that Ubuntu 26.04.1 is an officially validated build host. Therefore:

- Ubuntu 26.04.1 is Oyamium's intended Linux development/test target.
- Build compatibility must be demonstrated before claiming support.
- If the toolchain or system-library changes in 26.04.1 block a reproducible build, investigate a pinned container/VM environment rather than silently changing the baseline OS.
- Record the exact image, package versions, kernel, compiler/toolchain, and build arguments.

## Open environment decision

The Linux target distribution is selected. Ubuntu 26.04.1 build compatibility remains unverified. The exact Chromium source commit and its GitHub mirror availability are verified. A reproducible full dependency checkout and builds on both platforms remain pending.
