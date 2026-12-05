---
Order: 9
---
# Maintainers Guide

This page covers the day-to-day processes for ReactiveUI maintainers.

## Merging pull requests

/// steps
1. Ensure CI is green and at least one maintainer has approved.
2. Rename the PR title to follow [commit conventions](software-style-guide/commit-message-convention.md) — this becomes the squash-merge commit message.
3. **Squash and merge** into `main`.
4. Thank the contributor. If it is their first contribution, welcome them.
///

## Issue triage

- Label new issues appropriately. Use `help wanted` for issues suitable for external contributors.
- Close stale issues that have no activity and no clear reproduction. The repos use auto-close bots for this.
- For proposals or non-trivial feature requests, ask the author to open an issue that follows [start with an issue](pull-requests.md#start-with-an-issue), and agree on the approach before they write code.

## Creating a release

Releases are automated through a GitHub Actions pipeline defined in [actions-common](https://github.com/reactiveui/actions-common). The [ReactiveUI](https://github.com/reactiveui/ReactiveUI) repo is the reference implementation — not all repos have been converted yet, but this is the pattern we are rolling out across the organisation.

### Before you release

Make sure `main` is ready to ship: CI is green and there are no known regressions. You do not edit any version file. Versions come from git tags through [MinVer](https://github.com/adamralph/minver), and the release workflow creates the new tag for you.

### Trigger the release

/// steps
1. Go to the repo's **Actions** tab on GitHub.
2. Select the **Release** workflow from the left sidebar.
3. Click **Run workflow** and fill in the inputs below.
4. Confirm.
///

| Input | What it does |
|---|---|
| **Release level** | `patch`, `minor` or `major`. The workflow bumps the newest release tag by this level. |
| **Version** | Optional exact version, such as `23.4.1`. Use it for backport releases whose number does not follow from the newest tag. It replaces the release level. |
| **Channel** | `none` for a stable release. `alpha`, `beta` or `rc` cut a pre-release, such as `24.0.0-beta.1`. To finalise, run again with the same level and `none`. |
| **Source ref** | Optional tag, branch or commit to release from. Leave it blank to release from `main`. |

The pipeline handles everything else:

| Stage | Runner | What it does |
|---|---|---|
| **Build** | Windows | Works out the version, builds the solution in Release and packs the NuGet packages |
| **Sign** | Linux | Signs the packages with the Certum code signing certificate. See [Digital signature details](../documentation/security/index.md). |
| **Publish** | Linux | Pushes the signed packages to NuGet.org with OIDC trusted publishing, so no NuGet API key is stored |
| **GitHub Release** | Linux | Creates the release tag on the built commit, generates release notes from commit history with [GitReleaseNoteGenerator](https://github.com/glennawatson/GitReleaseNoteGenerator), and creates the GitHub Release with the packages attached |

The tag is only created after the packages are signed and published, so a failed build never leaves an orphan tag. GitHub releases are immutable once published. Anyone with write access to the repo can run the workflow.

### Versioning rules

We follow [Semantic Versioning](https://semver.org/):

- **Major** — breaking changes to the public API
- **Minor** — new features, non-breaking additions
- **Patch** — bug fixes, dependency updates, documentation

Use the `break:` commit prefix for breaking changes. The release note generator will highlight these prominently.

Builds between releases get a pre-release version worked out from the newest tag and the number of commits since it, such as `23.3.0-alpha.0.12`.

### Changes to `main`

`main` is protected. Every change, including release preparation, goes through a pull request with a passing `ci-result` check and an approval from a code owner. Force pushes and branch deletion are blocked.

## Team management

- Repository access is managed through GitHub teams under the [reactiveui organisation](https://github.com/reactiveui).
- Each repo has a `CODEOWNERS` file that determines required reviewers.
- New maintainers are added after sustained, quality contributions and a consensus among existing maintainers.
