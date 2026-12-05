---
Order: 6
---
# CI & Shared Tooling

ReactiveUI maintains consistent build infrastructure across all repositories through shared configurations and reusable GitHub Actions.

## actions-common

The [actions-common](https://github.com/reactiveui/actions-common) repository contains reusable GitHub Actions workflows that all ReactiveUI projects reference:

- **`workflow-common-setup-and-build.yml`**: the main build workflow. Handles restore, build, test, and code coverage collection. Highly parameterised to support different project types.
- **`workflow-common-release.yml`**: works out the release version, builds and packs, then signs the packages with the Certum certificate.
- **`workflow-common-create-release.yml`**: creates the release tag and the GitHub Release with generated notes.
- **`workflow-common-codeql.yml`**: CodeQL security scanning.
- **`workflow-common-scorecard.yml`**: OpenSSF Scorecard supply-chain checks.
- **`workflow-common-sonarcloud.yml`**: SonarCloud analysis.
- **`workflow-common-benchmarks.yml`** and **`workflow-common-benchmarks-ab.yml`**: BenchmarkDotNet runs, including A/B comparisons.

Shared workflows are referenced by full commit SHA, and Renovate keeps the pins up to date.

Individual repos call these workflows with project-specific parameters (target frameworks, workloads, platform flags). This means CI behaviour is consistent — a fix to the shared workflow improves all repos at once.

## Shared code quality configuration

Every repo uses the same set of analysers and formatting rules:

| Tool | Purpose | Configuration |
|---|---|---|
| `.editorconfig` | Formatting, naming conventions, C# style rules, rule severities | Repository root |
| StyleSharp Analyzers | Style, layout, documentation and the license file header | Via NuGet in `Directory.Build.props` |
| PerformanceSharp Analyzers | Allocation and performance checks | Via NuGet in `Directory.Build.props` |
| SecuritySharp Analyzers | Security checks | Via NuGet in `Directory.Build.props` |
| SonarAnalyzer.CSharp | Additional code quality checks | Via NuGet in `Directory.Build.props` |
| PublicApiSharp Analyzers | Public API baselines, one `PublicAPI/<tfm>/PublicAPI.txt` per target framework | Via NuGet in `Directory.Build.props` |
| .NET Analyzers | Built-in Roslyn analysis at latest level | `Directory.Build.props` |

These are pulled in via `Directory.Build.props` so individual projects don't need to reference them. The `.editorconfig` sets every rule's severity. Your IDE should format correctly if it supports EditorConfig.

## Versioning

Repositories use [MinVer](https://github.com/adamralph/minver), which works out the version from git tags:

- **Development builds**: a pre-release version made from the next minor version and the number of commits since the newest tag, such as `23.3.0-alpha.0.12`
- **Release builds**: the clean version from the tag the release workflow creates

There is no version file to edit. MinVer settings live in `src/Directory.Build.props`. MinVer needs the tags, so clone with full history.

## Reproducible builds

Release packages can be rebuilt from source and compared byte for byte. These settings make that possible:

| Setting | Where | Effect |
|---|---|---|
| `Deterministic` | .NET SDK default | The same inputs give the same output bytes |
| `ContinuousIntegrationBuild` | `Directory.Build.props`, set when `GITHUB_ACTIONS` is `true` | Source paths are rewritten to `/_/`, so the build folder does not end up in the binary |
| `DebugType` `embedded` | `Directory.Build.props` | The PDB lives inside the DLL, including the compiler version and source file checksums |
| Central package versions with transitive pinning | `Directory.Packages.props` | Every package version, direct or transitive, is fixed by the commit |
| MinVer | `Directory.Build.props` | The version comes from the release tag, not from the build machine |

To check a release:

/// steps
1. Download the package from NuGet.org and extract the DLL you want to check.
2. Read the compiler version from the DLL's embedded PDB. Install the .NET SDK that ships that compiler.
3. Check out the release tag on **Windows**. MSBuild writes its generated source files with the OS line endings, so a Linux or macOS build gives different checksums for those files.
4. Build with the CI settings, for example `dotnet build ReactiveUI.Core/ReactiveUI.Core.csproj -c Release -f net10.0 -p:ContinuousIntegrationBuild=true -p:EnableSourceLink=true -p:MinVerVersionOverride=<version>`.
5. Compare the built DLL with the one from the package. NuGet signatures cover the package, not the DLL, so the DLLs compare directly.
///

## Dependency management

All repos use [Renovate](https://github.com/renovatebot/renovate) for automated dependency updates with a shared configuration. See the dedicated [Renovate & Dependencies](renovate.md) page for full details on the setup, defaults, and package grouping rules.

## Release notes

Release notes are generated automatically from commit messages using [GitReleaseNoteGenerator](https://github.com/glennawatson/GitReleaseNoteGenerator). This is why following the [commit conventions](software-style-guide/commit-message-convention.md) matters — your commit type determines which section of the changelog your change appears in.
