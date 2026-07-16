# Security Policy

## Design

hreflang-forge only reads and writes files under the paths you pass it
(`--dir`, `--out`, `--params`, `--robots-txt`). It never executes code from
your project: `next.config.js`, i18n config files, and `middleware.ts` are
read as plain text and scanned with regex — never `require()`d, imported,
or `eval`'d. `--params` files are parsed with `JSON.parse`, not evaluated.

There is no network access, no telemetry, and no dependencies (so no
supply-chain surface beyond Node.js itself and the npm registry/GitHub
Actions delivering the package).

## Supported versions

Only the latest published version on npm is supported. Please upgrade
before reporting an issue.

## Reporting a vulnerability

Open a [GitHub issue](https://github.com/wonsukchoi/hreflang-forge/issues)
or, for anything you'd rather not post publicly, use [GitHub's private
vulnerability reporting](https://github.com/wonsukchoi/hreflang-forge/security/advisories/new)
on this repo.

Given the tool's scope (local file scanning/generation, no network, no
eval), the realistic risk surface is path handling (`--out`, `--robots-txt`,
`--dir` resolving outside the intended project) and regex complexity
(ReDoS) in the i18n/config detection patterns. Reports in those areas are
especially welcome.
