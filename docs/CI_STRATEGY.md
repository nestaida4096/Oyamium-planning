# GitHub Actions CI Strategy

## Decision

GitHub Actions is approved for the public Oyamium repository.

Use standard GitHub-hosted runners for lightweight CI and validation. Do not treat them as a full Chromium build environment.

## Standard runner constraints

As checked on 2026-11-28, standard public-repository runners provide:

- Linux x64: 4 vCPU, 16 GB RAM, 14 GB SSD.
- Windows x64: 4 vCPU, 16 GB RAM, 14 GB SSD.

Standard GitHub-hosted runners are free and unlimited for public repositories. This does not imply unlimited artifact storage, cache storage, or availability of larger runners.

## Appropriate CI workloads

Use standard runners for:

- Markdown and repository-structure checks.
- Formatting and static analysis for Oyamium-owned code.
- Unit tests and focused component tests that fit within runner limits.
- Small smoke tests that do not require a complete Chromium build.
- Validation of pinned revision metadata and build scripts.
- Build configuration checks that do not download or compile the full Chromium tree.

## Workloads not assigned to standard runners

Do not schedule a full Chromium source build on standard runners by default. Their 14 GB SSD is far below the Chromium build workspace requirement, and their 16 GB RAM does not provide a comfortable margin for a large build.

A full build environment remains a separate design decision. Candidate approaches may be evaluated later, but do not introduce paid larger runners or paid external infrastructure without a separate explicit decision.

## Workflow policy

- Prefer pull_request validation for changes targeting main and active development branches.
- Use push validation on active development branches when it provides useful feedback.
- Use workflow_dispatch for intentionally manual checks.
- Avoid scheduled workflows until there is a concrete need.
- Set the minimum required permissions for each workflow/job.
- Do not expose repository secrets to workflows triggered by untrusted fork pull requests.
- Do not use pull_request_target to execute untrusted pull-request code.
- Pin third-party actions to reviewed immutable commit SHAs where practical.
- Keep workflow jobs bounded with explicit timeouts.
- Upload only small, useful diagnostic artifacts; avoid retaining large build outputs or caches without a defined need.

## Initial rollout

1. Add a lightweight repository validation workflow.
2. Confirm it runs successfully on a feature branch.
3. Add language-specific checks only after the corresponding source code and toolchain are introduced.
4. Keep full Chromium builds out of standard CI until a sufficiently large, reproducible build host is selected.
