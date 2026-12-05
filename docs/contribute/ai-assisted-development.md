---
Order: 5
---
# AI-Assisted Development

We actively use AI coding tools across ReactiveUI and encourage contributors to do the same. Claude Code and GitHub Copilot are both used by maintainers day-to-day.

## Repo-level AI guidance

Most ReactiveUI repositories include agent instruction files that give AI tools context about the project:

- **`AGENTS.md`**: the single source of truth for AI assistance in each repo. It holds build and test commands, architecture context, coding standards, and AOT guidance.
- **`.github/copilot-instructions.md`**: in some repos, points GitHub Copilot to `AGENTS.md`.

If you use Claude Code or Copilot, these files are picked up automatically. They help the AI follow our conventions, use the right build commands, and understand the project structure.

## When AI tools help

- **Boilerplate and repetitive code** — reactive property declarations, command wiring, test scaffolding
- **Understanding unfamiliar code** — asking the AI to explain a binding pipeline or scheduler interaction
- **Refactoring** — renaming, modernising C# syntax, applying patterns consistently across files
- **Writing tests** — generating test cases from existing patterns
- **Commit messages and PR descriptions** — following our conventional commit format

## When to be careful

- **Public API design** — AI tools can generate plausible APIs that don't fit the framework's conventions. Open an issue and agree on API changes with the maintainers before you write code. See [start with an issue](pull-requests.md#start-with-an-issue).
- **AOT/trimming** — the AI may introduce reflection patterns that break AOT compatibility. Review generated code for `DynamicallyAccessedMembers`, `UnconditionalSuppressMessage`, and similar attributes.
- **Platform-specific code** — generated code may not account for multi-targeting constraints.
- **Complex Rx pipelines** — AI-generated observable chains can have subtle subscription lifecycle issues. Test thoroughly.

## You own what you submit

A human must check all work before it is submitted. Read every line the AI wrote, understand it, and run the build and tests yourself before you open a pull request.

We treat every contribution as your own work, however it was produced. If there is a problem with the code, it is your problem to explain and fix, not the tool's. You do not need to say whether you used AI, and you do not need to add AI attribution to commits or pull requests.

## Writing good prompts for ReactiveUI work

Point the AI at the `AGENTS.md` file in the repo you are working on. Beyond that:

- Ask it to follow the `.editorconfig`, the analyser rules and the [coding rules](software-style-guide/coding-rules.md)
- Tell it never to suppress an analyser warning. AI tools often reach for `#pragma` or `NoWarn` to get a clean build.
- Ask it to run the build and tests and report what it ran. Do not accept "it should pass".
- Specify TUnit (not xUnit/NUnit) for new tests
- Mention AOT compatibility requirements when working on core libraries
- Reference existing patterns — "follow the same style as `ReactiveCommand.CreateFromTask`" works well
