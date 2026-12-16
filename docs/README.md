# Template Documentation

This is the documentation for the template itself: how it is laid out, what it asks, how to change it, and the conventions and tools that go with changing it. It is never copied into a generated project. The documentation a generated project ships with lives under [`template/docs/`](../template/docs/README.md) instead.

1. [Project Template](project-template/README.md) — the repository as a Copier template.
   1. [Template Structure](project-template/template-structure.md) — the two-level layout, and the four problems it solves.
   2. [Questions](project-template/questions.md) — every question, what it feeds, and how to add one.
   3. [Licensing](project-template/licensing.md) — how the `LICENSE` file is produced, and which licenses take a copyright substitution.
   4. [Rendering and Updating](project-template/rendering-and-updating.md) — generating a project, and keeping it in step with the template.
   5. [Migration Guide](project-template/migration-guide.md) — what a project does by hand when it updates, release by release.
   6. [Authoring](project-template/authoring.md) — the delimiters, adding a file, and verifying a change.
2. [Development Setup](development-setup/README.md) — what to install and set up before working on the template.
   1. [Installing the Tools](development-setup/installing-the-tools.md) — Git, Node.js, Copier, what a render needs, and the optional GitHub CLI.
   2. [Setting up GitHub](development-setup/setting-up-github.md) — the labels, the repository settings, and the optional branch protection, as scripts.
   3. [Setting up Visual Studio Code](development-setup/setting-up-visual-studio-code.md) — installing the editor and its extensions.
3. [Conventions](conventions/README.md) — how the files on both sides of the split are written.
   1. [C# Style](conventions/csharp-style.md) — styling the C# in the template body, and placeholders in code.
   2. [Comments and Documentation](conventions/comments-and-documentation.md) — what the root and the body each explain, and how.
   3. [Markdown Style](conventions/markdown-style.md) — the shared Markdown rules, and placeholders in body Markdown.
   4. [Line Length](conventions/line-length.md) — the 150-character limit, and what a placeholder does to it.
   5. [File and Naming Conventions](conventions/file-and-naming-conventions.md) — naming files, and placeholders in paths.
   6. [Commit Messages](conventions/commit-messages.md) — the 50/72 rule, AI disclosure, and tag messages.
   7. [Git Workflow](conventions/git-workflow.md) — the branches and their names, rebasing, tags, and who runs which Git command.
   8. [GitHub Workflow](conventions/github-workflow.md) — issues, labels, milestones, pull requests, and releases.
   9. [Versioning](conventions/versioning.md) — the template's version, and its tags.
   10. [Changelog](conventions/changelog-entries.md) — recording each release, and the date of an unreleased one.
   11. [Dependency Management](conventions/dependency-management.md) — exact pins on both sides, and keeping shared tools in step.
   12. [Testing](conventions/testing.md) — rendering as the test suite, and the tests the body ships.
4. [Tooling](tooling/README.md) — the tools used to work on the template.
   1. [Visual Studio Code Integration](tooling/editor-integration.md) — the root's shared and local editor configuration.
   2. [Code Formatting (dprint)](tooling/formatting-dprint.md) — the root's formatter, and formatting the body in a render.
   3. [Markdown Linting (MarkdownLint)](tooling/linting-markdownlint.md) — the two Markdown configurations.
   4. [Spell Checking (CSpell)](tooling/spell-checking-cspell.md) — the two spelling configurations, and which one a word belongs in.
   5. [Secret Scanning (Betterleaks)](tooling/secret-scanning-betterleaks.md) — the two secret scanning configurations, and why the root's covers the body.
   6. [Claude Code Hooks](tooling/claude-code-hooks.md) — the root's hooks, and the hooks the body ships.

Start with [template structure](project-template/template-structure.md) if you have not worked on this repository before. The split between the root and `template/` is the thing that makes everything else make sense.
