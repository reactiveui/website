---
Order: 3
---
# Pull Requests

## Start with an issue

For anything beyond a trivial fix, open a good issue first and wait for a maintainer to agree before you write code. This is the most important step.

We have had to decline well-meant pull requests that did not fit the project's direction or clashed with other work. We hate doing that. It wastes your time and it is a bad experience for everyone. A short conversation in an issue first avoids it.

A good issue:

- **Says what you want to change and why.** Describe the problem you hit, not only the fix you have in mind.
- **Shows the use case.** A short code sample of how you would use the feature, or a small repro of the bug.
- **Sketches your plan.** Which types or APIs you expect to add or change, and whether anything breaks.
- **Lists the alternatives** you thought about, including doing nothing.

Wait until a maintainer agrees with the approach, then link the issue from your pull request.

You can still open a pull request without an issue, and we do accept good ones. Just know that you take the risk: if the change does not fit where the project is heading, we may have to decline it, however well it is written.

- **Trivial fixes** (typos, small bug fixes, one-line corrections) do not need an issue. Open a pull request directly.
- **Questions and open-ended ideas** fit better in [GitHub Discussions](https://github.com/reactiveui/ReactiveUI/discussions).
- Search [existing pull requests](https://github.com/reactiveui/reactiveui/pulls) and issues first to avoid duplicate effort.

## Forking and cloning

Most contributors will work from a fork. There are three ways to get started:

=== "GitHub CLI (recommended)"

    The `gh` CLI handles fork creation, cloning, and remote setup in one step:

    ```shell
    gh repo fork reactiveui/<repo-name> --clone
    cd <repo-name>
    ```

    This creates your fork on GitHub, clones it locally, and sets up `origin` (your fork) and `upstream` (reactiveui) remotes automatically.

=== "Web UI + command line"

    1. Click **Fork** on the repo's GitHub page
    2. Clone your fork:

        ```shell
        git clone https://github.com/<your-username>/<repo-name>.git
        cd <repo-name>
        git remote add upstream https://github.com/reactiveui/<repo-name>.git
        ```

=== "GitHub.dev or Codespaces"

    For documentation or small code changes, press ++period++ on any repo page to open it in [github.dev](https://docs.github.com/en/codespaces/the-githubdev-web-based-editor), or use [GitHub Codespaces](https://docs.github.com/en/codespaces) for a full cloud dev environment with build support.

!!! info

    Use a full clone, not a shallow one. The version comes from git tags, so the build needs the history. If you already have a shallow clone, run `git fetch --unshallow`.

## Keeping your fork up to date

```shell
git fetch upstream
git rebase upstream/main
```

Or use the **Sync fork** button on your fork's GitHub page — see [GitHub's syncing docs](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork).

## Making changes

/// steps
1. Create a branch from `main`:

    ```shell
    git checkout -b my-fix-branch main
    ```

2. Make your changes:
    - Follow the [code style guide](software-style-guide/code-style.md) and the [coding rules](software-style-guide/coding-rules.md)
    - Include tests for new behaviour or bug fixes
    - Keep the change to what the pull request is about. Leave unrelated clean-ups for their own pull request.
    - Ensure the build and all tests pass locally. See [before you open a pull request](building-and-testing.md#before-you-open-a-pull-request).

3. Commit using [conventional commits](software-style-guide/commit-message-convention.md):

    ```
    fix: correct nullable handling in WhenAnyValue
    ```

4. Push to your fork and open a PR:

    ```shell
    git push origin my-fix-branch
    ```

    Then open a PR against `reactiveui/<repo-name>:main`. GitHub prompts you when you visit your fork.
///

## What happens next

- CI runs automatically — build, tests, and code analysis must all pass.
- A maintainer will review your PR. We may suggest changes — push additional commits to your branch.
- Once approved, a maintainer will squash-merge your PR.

## API surface changes

If your change modifies the public API, regenerate the public API baselines. See [building & testing](building-and-testing.md#public-api-baselines) for details. Include the updated `PublicAPI.txt` files in your PR.
