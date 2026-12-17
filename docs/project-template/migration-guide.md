# Migration Guide

This article covers what a generated project does by hand when it updates to a newer release of the template, in addition to what `copier update` does on its own. The message Copier shows after an update lists these steps briefly and links here.

There is one section per pair of consecutive releases, newest first. A project that skipped releases works through every section from the release it was generated from or last updated to, up to the release it updates to, oldest first. `.copier-answers.yml` records that release as `_commit`.

## Every Update

Some steps apply to every update, whatever changed (see [rendering and updating](rendering-and-updating.md#updating-a-project)):

- **Resolve the conflicts.** Copier applies the difference between the two releases to the project, and leaves a change that collides with the project's own as conflict markers in the file, or as a `.rej` file next to it.
- **Bring the lock files up to date.** When an update changed `package.json`, run `npm install`, and when it changed `Directory.Packages.props`, run `dotnet restore`. Commit the updated `package-lock.json` and `packages.lock.json` files with the update, since continuous integration fails on outdated ones.
- **Read the changelog.** The [changelog](../../CHANGELOG.md) of every release in between lists what changed, from the point of view of a generated project.
- **Update the files the project owns by hand.** Copier never updates the [files the template only creates](rendering-and-updating.md#files-the-template-only-creates), such as `README.md` and the logo. The sections below say when one of them changed, and how to carry the change over.

## Migrate from v1.2.0 to v1.3.0

### The .NET SDK 10.0.405

The default SDK is now 10.0.405, and the newest patch of the 10.0.1xx band is 10.0.116. Both carry the security fixes of .NET 10.0.16. The pinned SDK is the answer to `dotnet_sdk_version`, so an update keeps the recorded version. Raise it with the update itself, which rewrites `global.json`:

```shell
copier update --defaults --data dotnet_sdk_version=10.0.405
```

A project on the 10.0.1xx band passes `10.0.116` instead. Install the new SDK before building (see the project's `docs/developer-manual/development-setup/installing-the-tools.md`).

### Betterleaks

`npm run lint` now runs a new script, `lint:betterleaks`, which scans the working tree for secrets, such as API keys, tokens, and passwords, with [Betterleaks](https://github.com/betterleaks/betterleaks), and the `Linters` workflow also scans every commit of the Git history. The update brings the script, the configuration in `.betterleaks.toml`, the empty ignore file `.betterleaksignore`, the workflow steps, and the project's new `docs/developer-manual/tooling/secret-scanning-betterleaks.md` along by itself, and the workflow installs Betterleaks on its own.

Betterleaks is a single program rather than an npm package, so `npm install` does not install it, and every developer of the project installs it by hand, preferably in the version that `BETTERLEAKS_VERSION` in `.github/workflows/linters.yml` pins. Without it, `npm run lint` fails:

```shell
brew install betterleaks           # macOS
pip install betterleaks-cli        # Windows
pipx install betterleaks-cli       # Linux
```

Then scan the working tree and the history before the update is committed, since the workflow runs both. The second command is the one the workflow runs:

```shell
npm run lint:betterleaks
betterleaks git . --config .betterleaks.toml --ignore-file .betterleaksignore --allow-signature betterleaks:allow --validate=false --analyze=false --redact
```

- **A finding in the working tree** is a secret in a file Git does not ignore. Move it out of the file, for example into an environment variable or the .NET user secrets. If the file is meant to stay on the machine, add it to `.gitignore`, and a matching path to the prefilter in `.betterleaks.toml`, which mirrors `.gitignore`.
- **A finding in the history** is a secret that was committed, and it stays in the history even after it is deleted. Revoke it with the service that issued it, and replace it. Then run `betterleaks fingerprint`, paste the secret when it asks for it, and add the fingerprint it prints to `.betterleaksignore`, with a comment line saying why, so that the workflow passes.
- **A false positive,** such as a test value that only looks like a key, gets a `betterleaks:allow` comment on its line, or a `.betterleaksignore` entry where the line cannot be changed.

### Betterleaks in the Read Me

`README.md` is only created by the template, so the update leaves it alone. Its "Developer Setup" section now names Betterleaks among the requirements, and its "Linting" section lists Betterleaks with its configuration file and the `npm run lint:betterleaks` script. Copy both sections from a fresh render.

### The `accessibility` Label

GitHub has added `accessibility` to the default labels of a new repository, and the script in the project's `docs/developer-manual/development-setup/setting-up-github.md`, which the update brings along, now deletes it with the other default labels. A repository that was set up with the script before keeps the label, if it was created after GitHub added it. Delete it by hand, which fails harmlessly if the repository does not have it:

```shell
gh label delete accessibility --yes
```

## Migrate from v1.1.0 to v1.2.0

### The .NET SDK 10.0.404

The default SDK is now 10.0.404, and the newest patch of the 10.0.1xx band is 10.0.115. Both carry the security fixes of .NET 10.0.15. The pinned SDK is the answer to `dotnet_sdk_version`, so an update keeps the recorded version. Raise it with the update itself, which rewrites `global.json`:

```shell
copier update --defaults --data dotnet_sdk_version=10.0.404
```

A project on the 10.0.1xx band passes `10.0.115` instead. Install the new SDK before building (see the project's `docs/developer-manual/development-setup/installing-the-tools.md`).

### Node.js 26

The linters and the formatter now run on Node.js 26, the active long-term support release, which `.nvmrc` pins and `engines` in `package.json` requires. The update raises both, and continuous integration reads the version from `.nvmrc`, but every developer of the project installs Node.js 26 by hand, and then installs the npm packages again:

```shell
nvm install
npm install
```

### Copier 9.10.3

The template now needs Copier 9.10.3 or newer, and Copier refuses to update to it with an older version. Upgrade Copier first, for example with `pipx upgrade copier` or `uv tool upgrade copier`.

Before 9.10.3, an update from v1.0.0 deleted every [file the template only creates](rendering-and-updating.md#files-the-template-only-creates), such as `README.md`, `CHANGELOG.md`, and the logo, instead of leaving them alone. A project that was updated from v1.0.0 to v1.1.0 with an older Copier checks whether that update deleted any of them, and restores them from the commit before the update:

```shell
git restore --source <commit-before-the-update> -- README.md CHANGELOG.md
```

### Continuous Integration

The `Linters` and `Tests` workflows no longer run on a push to a work branch, only on pull requests and on pushes to the default and the integration branch. A work branch is checked once its pull request is open, so open a draft pull request to have it checked early. The update brings the changed workflows and the new `Pull Requests` workflow along by itself.

### Branch Protection

Optionally, protect the default and the integration branch with the rulesets of the new branch protection script in `docs/developer-manual/development-setup/setting-up-github.md`. It needs a public repository, or a paid GitHub plan for a private one. Run it after the update is merged into both branches, so that the checks it requires already exist.

### Releases

A new `Release` workflow creates the annotated tag and the GitHub Release once the release pull request is merged into the default branch, and attaches the library's package and symbol package to it (see the generated project's `docs/developer-manual/conventions/versioning.md`). The update brings the workflow and its script, `.github/scripts/prepare-release.py`, along by itself, so the next release is tagged by the workflow, and the tag and the GitHub Release are no longer created by hand.

The script reads the newest release from `CHANGELOG.md`, which is only created by the template, so it keeps whatever layout the project gave it. The `Linters` workflow now runs the script as a dry run on every pull request, and fails when it cannot read the changelog. Run it before the update is committed, and fix what it reports, so that the newest release has its `## Release vX.Y.Z` heading, its date paragraph, and a flat list of bullets:

```shell
python3 .github/scripts/prepare-release.py --dry-run
```

### NuGet Publishing

The new question `publish_to_nuget` asks whether the library is published to nuget.org, and defaults to yes, unless the project is licensed as `UNLICENSED`, which nuget.org rejects. With yes, the `Release` workflow gets a second job that publishes the package and the symbol package of every GitHub Release to nuget.org through NuGet's trusted publishing, which needs no API key in the repository. Set it up before the next release, as the generated project's `docs/developer-manual/development-setup/setting-up-github.md` describes in its "NuGet Trusted Publishing" section: a trusted publishing policy on nuget.org for the repository, `release.yml`, and the `nuget` environment, and the `NUGET_USER` secret of that environment. Without it, the release is still tagged and created, and only its publish job fails.

A library under any other license that is not published answers no on the update:

```shell
copier update --defaults --data publish_to_nuget=false
```

The package is then still packed and attached to every GitHub Release, under its recorded `package_id`. `README.md`, and the user manual's `README.md` and `getting-started.md`, are only created by the template, so they keep describing the installation from nuget.org. Copy the "Installation" section of `README.md`, the "Installing the Package" section of `getting-started.md`, and the sentence on where the package is distributed in the user manual's `README.md` from a fresh render with the same answers.

### Link Checking

MarkdownLint now also checks that every relative link points to a file that exists, and every link to a heading of another file to a heading that exists (see the generated project's `docs/developer-manual/tooling/linting-markdownlint.md`). The update brings the rule along, in `package.json`, `.markdownlint.yml`, and the new `.markdownlint-cli2.yaml`. Install it, and fix every broken link the linters then report, before the update is committed, since continuous integration fails on them:

```shell
npm install
npm run lint:markdownlint
```

`README.md` is only created by the template, so its "Linting" section keeps describing MarkdownLint without the link check. Optionally, copy the MarkdownLint line of that section from a fresh render.

### The Sample App

The name, the directory, and the namespace of the sample app are now answers, `sample_app_name`, `sample_app_slug`, and `sample_app_namespace` (see [questions](questions.md#the-sample-app)). Their defaults are the names the sample app had so far, so an update with `--defaults` changes nothing.

A project that wants to rename its sample app passes the new answers to the update:

```shell
copier update --defaults --data sample_app_name="CLI.NET Core Playground" --data sample_app_slug=playground --data sample_app_namespace=CliNetCore.Playground
```

The update moves the project file, the `.globalconfig`, and every path that names the sample app to the new directory, but it leaves `Program.cs` and `README.md` in `source/sample-app/`, since the template only creates them. Move both into the new directory, delete the old one, and change the title of the read me to the new name:

```shell
git mv source/sample-app/Program.cs source/sample-app/README.md source/playground/
```

A project that already renamed its sample app by hand can answer with its own names instead, which brings the template's paths in line with them.

## Migrate from v1.0.0 to v1.1.0

### The Lock Files

The update raises dprint in `package.json` and Nullable.Extended.Analyzer in `Directory.Packages.props`, so bring the lock files up to date and commit them with the update:

```shell
npm install
dotnet restore "source/<Product Name>.slnx"
```

### The Read Me

`README.md` is only created by the template, so `copier update` leaves it alone. Three parts of it changed:

- **The title line.** The logo used to sit above the title text. Replace the first line, and the comment below it, with the new title line, which keeps the logo on the same line as the title:

  ```markdown
  # <img src="docs/assets/images/header-logo-light.svg#gh-light-mode-only" alt="Logo" height="40" align="top"> <img src="docs/assets/images/header-logo-dark.svg#gh-dark-mode-only" alt="Logo" height="40" align="top"> Product Name
  ```

- **The "Developer Setup" section.** It linked to `docs/developer-manual/tooling/developer-setup.md`, which moved to the new development setup section. Replace its content, including the code listing, with a short list of the requirements and a link to `docs/developer-manual/development-setup/README.md`.
- **The "Visual Studio Code Integration" section.** Remove it. How to run the tasks is now described in `docs/developer-manual/tooling/editor-integration.md`.

A fresh render with the project's own answers shows the new read me in full (see [files the template only creates](rendering-and-updating.md#files-the-template-only-creates)).

### The Logo

From v1.1.0 on, an update also leaves the logo files, the logo design article, and the index of the User Manual alone, so that a project's own logo and articles are never overwritten, and it no longer creates a file the template only creates again once the project has deleted it (see [files the template only creates](rendering-and-updating.md#files-the-template-only-creates)). This already applies to the update to v1.1.0 itself.

The new title line of the read me expects the header logos cropped to the drawing and 40 pixels high, which the placeholder's `docs/assets/images/header-logo-dark.svg` and `header-logo-light.svg` now are. A project that still uses the placeholder logo copies both files from a fresh render. A project with its own logo crops its own header logos the same way instead (see the project's `docs/developer-manual/logo-design.md`).

### The .NET SDK

The default SDK is now 10.0.403, and the newest patch of the 10.0.1xx band is 10.0.114. Both carry the security fixes of .NET 10.0.14. The pinned SDK is the answer to `dotnet_sdk_version`, so an update keeps the recorded version. Raise it with the update itself, which rewrites `global.json`:

```shell
copier update --defaults --data dotnet_sdk_version=10.0.403
```

A project on the 10.0.1xx band passes `10.0.114` instead. Install the new SDK before building (see the project's `docs/developer-manual/development-setup/installing-the-tools.md`).

### The Labels on GitHub

Dependabot now labels its pull requests with a `Dependabot:` label per ecosystem instead of the labels it created itself. Dependabot never creates a label, so:

1. Create the new labels, and the new `Type: Release` label for the release issue and its pull requests, with the label script in the project's `docs/developer-manual/development-setup/setting-up-github.md`. The script also brings the existing labels in step with the GitHub workflow.
2. Delete the labels Dependabot created itself: `dependencies`, and one per ecosystem, such as `github_actions` and `javascript`.
3. Add the new labels to the Dependabot pull requests that are still open, since Dependabot does not relabel them.

### The Repository Settings

The new `docs/developer-manual/development-setup/setting-up-github.md` also has a script for the repository settings: merge commits only, the pull request's title and description as the default merge message, and no wiki and no projects. Run it if the repository is not set up that way yet.

## Related

- [Rendering and updating](rendering-and-updating.md) — what `copier update` does, and what it leaves alone.
- [Versioning](../conventions/versioning.md) — the releases this guide moves between.
- [Changelog](../conventions/changelog-entries.md) — how the template's changelog records each release.
