---
Order: 3
---
# Contributing to ReactiveUI

ReactiveUI is a collection of around 15 actively maintained projects under the [reactiveui](https://github.com/reactiveui) GitHub organisation. We welcome contributions of all kinds — bug fixes, features, documentation, and test coverage.

## Quick start

/// steps
1. Find something to work on — check [issues labelled `help wanted`](https://github.com/search?q=org%3Areactiveui+label%3A%22help+wanted%22+state%3Aopen&type=issues) across the org
2. **For anything beyond a trivial fix, open a good issue first and wait for a maintainer to agree.** See [start with an issue](pull-requests.md#start-with-an-issue) for what to include and why it matters.
3. Read the [building & testing](building-and-testing.md) guide to get a repo compiling locally
4. Follow the [code style](software-style-guide/code-style.md), [coding rules](software-style-guide/coding-rules.md) and [commit conventions](software-style-guide/commit-message-convention.md). For documentation, follow [writing documentation](writing-docs.md).
5. Open a [pull request](pull-requests.md)
///

## Key repositories

| Repository | Description |
|---|---|
| [ReactiveUI](https://github.com/reactiveui/ReactiveUI) | Core framework — ReactiveObject, ReactiveCommand, bindings |
| [Primitives](https://github.com/reactiveui/Primitives) | Streams, operators, sequencers and extension helpers that ReactiveUI is built on |
| [splat](https://github.com/reactiveui/splat) | Cross-platform utilities and service location |
| [DynamicData](https://github.com/reactivemarbles/DynamicData) | Reactive collections |
| [ReactiveUI.Validation](https://github.com/reactiveui/ReactiveUI.Validation) | Validation helpers |
| [ReactiveUI.SourceGenerators](https://github.com/reactiveui/ReactiveUI.SourceGenerators) | Source generators for ReactiveUI |
| [Akavache](https://github.com/reactiveui/Akavache) | Async key-value store |
| [refit](https://github.com/reactiveui/refit) | Type-safe REST client |
| [Sextant](https://github.com/reactiveui/Sextant) | View-model first navigation |
| [Fusillade](https://github.com/reactiveui/Fusillade) | HTTP request prioritisation for mobile |
| [actions-common](https://github.com/reactiveui/actions-common) | Shared CI workflows and GitHub Actions |

## Where to ask questions

Use [GitHub Discussions](https://github.com/reactiveui/ReactiveUI/discussions). Post in the discussion section of the specific repo your question relates to. For general questions, use the [main ReactiveUI discussions](https://github.com/reactiveui/ReactiveUI/discussions).

## Code of Conduct

All participants are expected to follow our [Code of Conduct](../code-of-conduct.md). If you experience or witness unacceptable behaviour, contact us at [hello@reactiveui.net](mailto:hello@reactiveui.net).

## License

ReactiveUI projects are released under the [MIT license](https://github.com/reactiveui/ReactiveUI/blob/main/LICENSE). All new source files must include the license header for that project. The header differs between repositories, so use the `file_header_template` in the repository's `.editorconfig`. Most IDEs add it automatically, and the analysers fail the build if it is missing.
