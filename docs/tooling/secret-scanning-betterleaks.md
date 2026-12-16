# Secret Scanning (Betterleaks)

This article covers secret scanning, at the root and in the template body.

## The Root's Configuration

[Betterleaks](https://github.com/betterleaks/betterleaks) finds secrets, such as API keys, tokens, and passwords, in the template's own files and in their Git history. It is configured in the root's [`.betterleaks.toml`](../../.betterleaks.toml), which uses Betterleaks' default rules and adds a prefilter for the files Git ignores. It is the successor of Gitleaks, by the same author, which only receives security fixes any more.

Unlike every other root configuration, it does not exclude `template/`. A secret in the body would reach every generated project, so the root's scan is what finds it before a render ever does. Betterleaks reads the files as plain text, so the placeholders do not get in its way.

## Running It

```shell
npm run lint:betterleaks
```

The script scans the working tree with `betterleaks fs`, and `npm run lint` runs it after the other linters. Betterleaks is a single program rather than an npm package, so `npm ci` does not install it (see [installing the tools](../development-setup/installing-the-tools.md#betterleaks)).

The `Linters` workflow installs a pinned release, runs `npm run lint`, and then scans every commit with `betterleaks git`, which is why its checkout fetches the full history (see [testing](../conventions/testing.md#continuous-integration)). The `Tests` workflow installs the same release, because every generated project's `npm run lint` runs Betterleaks too. Both install it through the local action [`.github/actions/install-betterleaks`](../../.github/actions/install-betterleaks/action.yml), which pins the version and the SHA-256 checksum of the archive in one place.

## The Options of Every Scan

The npm script and the history scan of the workflow pass the same options, on both sides:

- **`--config .betterleaks.toml`**, because Betterleaks never discovers a configuration on its own. Without it, the scan silently runs with the default configuration and reports the files Git ignores.
- **`--ignore-file .betterleaksignore`**, for the same reason. A missing ignore file makes the scan incomplete, so each side has one, even while it lists nothing but its header comment.
- **`--allow-signature betterleaks:allow`**, so that `betterleaks:allow` is the only in-line marker that silences a finding. Betterleaks also honors `gitleaks:allow` by default, and limiting it to one marker keeps the name of a tool the project does not use out of its files.
- **`--validate=false` and `--analyze=false`**, so that no secret a scan finds is ever sent to the service that issued it. Both are off by default, but the environment variables `BETTERLEAKS_VALIDATE` and `BETTERLEAKS_ANALYZE` turn them on, and the explicit options win over them. Never add `-v` to a scan: in Betterleaks it is short for `--validate`, not for a verbose output.
- **`--redact`**, so that a finding never prints the secret itself, and **`--no-banner` and `--no-color`**, so that the output is plain enough for the problem matchers of the [editor integration](editor-integration.md).

## The Prefilter Mirrors `.gitignore`

`betterleaks fs` scans every file, including the ones Git ignores, and has no option to honor `.gitignore`. An ignored file is where a secret belongs that is meant to stay on a machine, such as a personal editor setting, so the prefilter skips every path `.gitignore` ignores. The same holds on both sides: the root's `.betterleaks.toml` mirrors the root's `.gitignore`, and the body's mirrors the body's. Change the two lists of a side together.

The prefilter also skips `.git/`, which a filesystem scan would otherwise read as files, since the history is scanned by `betterleaks git` instead. The paths of a filesystem scan start with `./`, while those of a history scan do not, so a pattern that is anchored to the root starts with `^(?:\./)?`.

Betterleaks' default prefilter already skips `node_modules/` and the lock files, which the prefilters still name, so that each one reads as a complete mirror.

## The Body's Configuration

`template/.betterleaks.toml` and `template/.betterleaksignore` are template files like any other, and check the generated project. Neither may contain a `[[`, which the remapped delimiters would read as a placeholder (see [authoring](../project-template/authoring.md)). The prefilter is an expression whose list opens with a single `[`, so it never does.

The body's `Linters` workflow cannot use the root's local action, since `.github/actions/` is not part of the body, so it installs Betterleaks itself, with the version and the checksum in its `env`. The root and the body pin the same version (see [dependency management](../conventions/dependency-management.md#keep-shared-tools-in-step)).

## Handling Findings

A finding is a real secret until proven otherwise. A secret that was committed or pushed is revoked first, since rewriting the history does not take it back from the clones that already have it. A false positive, such as an example value in an article that only looks like a key, is marked with a `betterleaks:allow` comment on its line. Where that is not possible, as for a revoked secret that stays in the history, the fingerprint that `betterleaks fingerprint` prints for it goes into `.betterleaksignore`, with a comment saying why. The prefilter is never widened to silence a finding in a committed file.

The generated project's [secret scanning](../../template/docs/developer-manual/tooling/secret-scanning-betterleaks.md) article spells this out for its developers.

## Related

- [Spell checking (CSpell)](spell-checking-cspell.md) — the other linter that checks both sides from the root.
- [Tooling](README.md) — the full tool set.
- [Secret scanning (Betterleaks)](../../template/docs/developer-manual/tooling/secret-scanning-betterleaks.md) — the generated project's secret scanning setup.
