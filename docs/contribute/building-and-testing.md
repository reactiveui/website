---
Order: 2
---
# Building & Testing

All ReactiveUI repositories follow the same build conventions. If you can build one, you can build any of them.

## Prerequisites

- The [.NET 11 SDK](https://dotnet.microsoft.com/download). Libraries target `net10.0` and `net11.0`, and the .NET 11 SDK builds both.
- An IDE that supports .NET (Visual Studio 2026, Rider, VS Code with C# Dev Kit)
- For platform-specific projects (WPF, WinUI, MAUI, Android, Apple), you may need workloads installed via `dotnet workload restore` from the `src/` directory

## Clone and build

```shell
git clone https://github.com/reactiveui/<repo-name>.git
cd <repo-name>/src
dotnet restore
dotnet build
```

!!! info

    Use a full clone, not a shallow one. The version is worked out from git tags with MinVer, so the build needs the history and tags.

Most repositories keep their solution file under `src/` in the `.slnx` format. Check the repo's README if the layout differs.

## Run tests

```shell
cd src
dotnet test --project <TestProject>/<TestProject>.csproj
```

Tests use [TUnit](https://github.com/thomhurst/TUnit) with Microsoft Testing Platform (MTP).

Key differences from VSTest:

- TUnit/MTP arguments go **after** `--`
- Do **not** use `--no-build`. Always build before testing.
- Detailed output: `dotnet test --project <TestProject>/<TestProject>.csproj -- --output Detailed`

### Writing tests

- Make every test `public async Task` and `await` every assertion. A TUnit assertion that is not awaited checks nothing, and the test passes anyway.
- Name the test class after the production class it tests: `ReactiveCommandTests` tests `ReactiveCommand`. Do not name test files after why they exist, such as `CoverageTests` or `EdgeCaseTests`.
- Split a test class into `partial` files only when it has clearly separate areas, such as `RoutingStateTests.Navigation.cs`.
- Give every test a one-line `<summary>` that states the behaviour under test. Document data-driven parameters with `<param>`.
- Never block on a task or sleep in a test. For time-based Rx code, use a virtual-time scheduler and advance it. For other background work, wait for the condition with a bounded timeout.
- Assert, do not print. A `Console.WriteLine` in a test checks nothing.
- A bug fix comes with a test that fails before the fix and passes after it.
- Keep state that is shared across tests out of static fields. Use a TUnit test executor to set it up and restore it for each test.

### Before you open a pull request

- Build every target framework you can, not just one. Code often passes on one framework and fails on another.
- Fix every analyser warning. A green build with warnings is not finished.
- Run the full test suite when you change shared code.
- Say in the pull request what you ran and what passed.

### Public API baselines

Every shipping library checks in its public API surface as `PublicAPI/<tfm>/PublicAPI.txt`, one file per target framework. [PublicApiSharp](https://www.nuget.org/packages/PublicApiSharp.Analyzers) fails the build when the public API changes and the baseline does not match.

If the change is intentional, regenerate the baseline for each target framework and commit it with your code change:

```shell
cd src
dotnet format analyzers <Project>/<Project>.csproj -f <tfm> --diagnostics PAS0001 PAS0003 --severity info
```

Reviewers read the baseline diff to see exactly what changed in the public API.

## Code analysis

Builds run several analysers automatically:

- **StyleSharp**: style, layout, documentation and the license file header
- **PerformanceSharp**: allocation and performance checks
- **SecuritySharp**: security checks
- **SonarAnalyzer**: additional code quality checks
- **.NET Analyzers**: built-in Roslyn analysers at `AnalysisLevel=latest`
- **Nullable reference types**: enabled across all projects; warnings are errors

The `.editorconfig` at the repository root configures all formatting rules and rule severities. Your IDE should pick these up automatically. If an analyser flags something, fix it. CI treats warnings as errors.

!!! note

    **Zero pragma policy**: do not use `#pragma warning disable`, `NoWarn` or `.editorconfig` severity changes. Analyser warnings must be fixed, not suppressed. A `[SuppressMessage]` with a justification is a last resort and needs a maintainer's agreement first. See [Coding Rules](software-style-guide/coding-rules.md#analyser-warnings).

## Multi-targeting

ReactiveUI projects multi-target extensively. A typical project may target:

- `net10.0`, `net11.0`
- `net47` to `net481` (.NET Framework) for Windows builds
- Windows TFMs such as `net10.0-windows10.0.19041.0` for WPF, WinForms and WinUI
- Android and Apple TFMs (iOS, tvOS, macOS, Mac Catalyst)

You do not need all target platforms installed to contribute. Windows targets build on any OS. Apple targets build only on macOS and Windows. Build and test against the TFMs you have available, and CI will cover the rest.
