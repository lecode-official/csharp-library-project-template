# Secret Scanning (Betterleaks)

This article covers how secrets, such as API keys, tokens, and passwords, are kept out of the repository.

[Betterleaks](https://github.com/betterleaks/betterleaks) finds secrets in files and in the Git history. It is configured in [`.betterleaks.toml`](../../../.betterleaks.toml), which uses Betterleaks' default rules. They recognize the secrets of most services, as well as private keys and generic credentials.

A secret that was pushed is in the history for good, even after the commit that removes it, and everyone with a clone has a copy. Once that happened, deleting it is not enough: it has to be revoked and replaced. Betterleaks exists so that it is found before that point.

## Running It

```shell
npm run lint:betterleaks
```

The script scans the working tree with `betterleaks fs`, so it finds a secret in a file before it is committed, whether the file is staged or not. `npm run lint` runs it after the other linters.

Betterleaks is a single program rather than an npm package, so `npm ci` does not install it. Install it once, as [installing the tools](../development-setup/installing-the-tools.md#betterleaks) describes. Without it, the script fails, and `npm run lint` with it.

The script passes these options:

- **`--config .betterleaks.toml` and `--ignore-file .betterleaksignore`**, because Betterleaks never discovers either file on its own. A missing ignore file makes the scan fail, so `.betterleaksignore` stays in the repository even while it lists nothing.
- **`--allow-signature betterleaks:allow`**, so that `betterleaks:allow` is the only in-line marker that silences a finding (see [handling findings](#handling-findings)).
- **`--validate=false` and `--analyze=false`**, so that no secret the scan finds is ever sent to the service that issued it, even when the environment variables `BETTERLEAKS_VALIDATE` or `BETTERLEAKS_ANALYZE` are set. When running Betterleaks by hand, never add `-v`: it is short for `--validate`, not for a verbose output.
- **`--redact`**, so that a finding shows the rule, the file, and the line, but never the secret itself. A secret that is printed into a terminal or a log has leaked a second time.

## Ignored Files

`betterleaks fs` scans every file of the working tree, including the ones Git ignores. An ignored file is exactly where a secret belongs that is meant to stay on the machine, such as `.env` or a personal editor setting, so the prefilter in `.betterleaks.toml` skips everything [`.gitignore`](../../../.gitignore) ignores. **The two lists change together:** a new entry in `.gitignore` gets a matching path in the prefilter, and the reverse. A path that is anchored to the repository root starts with `^(?:\./)?`, because the paths of the working tree start with `./`, while those of the history do not.

The prefilter also skips `.git/`, since the history is scanned on its own, and Betterleaks' own default prefilter already skips `node_modules/` and the lock files.

## Continuous Integration

The [linters workflow](continuous-integration.md#linters-workflow) runs `npm run lint:betterleaks` like a developer does, and then scans every commit of the history with `betterleaks git`, with the same options. That finds a secret that was committed and later deleted, which the working tree no longer shows. The checkout fetches the full history for it.

## Handling Findings

A finding is a real secret until proven otherwise.

- **A secret that was never committed:** remove it from the file, and move it where it belongs, such as an environment variable, a `.env` file, the .NET user secrets, or a secret of the repository on GitHub.
- **A secret that was committed or pushed:** revoke it with the service that issued it, and replace it, before anything else. Rewriting the history afterwards does not make it secret again, since every clone and every fork still has it. Once it is revoked, add its fingerprint to `.betterleaksignore`, as for a false positive.
- **A false positive,** such as a test value that only looks like a key: mark the line with a `betterleaks:allow` comment. Where the line cannot be changed, run `betterleaks fingerprint`, paste the value when it asks for it, which it does not echo, and add the fingerprint it prints to `.betterleaksignore`, one per line, with a comment line above it saying why.

Do not widen the prefilter in `.betterleaks.toml` to silence a finding. It is for files Git ignores, never for files that are committed.

## Related

- [Tooling](README.md) — the full linter set.
- [Continuous integration](continuous-integration.md) — the pinned version used there.
- [Dependency management](../conventions/dependency-management.md) — how that version is raised.
