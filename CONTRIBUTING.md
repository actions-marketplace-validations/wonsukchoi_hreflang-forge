# Contributing

Thanks for looking at hreflang-forge. It's intentionally small: a single
zero-dependency file. Keep that in mind before adding anything.

## Ground rules

- **Zero dependencies stays zero.** No `npm install` in `bin/hreflang-forge.js`.
  If a feature genuinely needs a dependency, it probably doesn't belong here.
- **Single file stays single.** `bin/hreflang-forge.js` is the whole tool.
  Don't split it into modules unless the file becomes unmanageable — it
  isn't yet.
- **Node >= 14 only** — no syntax or built-ins newer than that (check
  `package.json` `engines` before using something new).

## Getting started

```bash
git clone https://github.com/wonsukchoi/hreflang-forge.git
cd hreflang-forge
npm test
```

No install step — there's nothing to install.

## Making changes

1. Fork and branch off `main`.
2. Add or update a fixture under `test/fixtures/` if you're changing route
   detection, i18n detection, or URL generation. Fixtures are plain
   directories with empty page files — see the existing ones for the
   pattern.
3. Add a test in `test/run.js` covering the change. The suite spawns the CLI
   as a subprocess and asserts on stdout/stderr — no mocking needed.
4. Run `npm test` — all tests must pass.
5. Update `README.md` if you added or changed a flag.
6. Open a PR describing what changed and why.

## Reporting bugs

Include:
- The relevant part of your `app/`/`pages/` structure (or a minimal repro)
- Your i18n setup (`next.config.js` `i18n` block, or your i18n config file)
- The command you ran and the actual vs. expected output

## What's in scope

- Route detection accuracy (App Router, Pages Router, route groups, parallel
  routes, catch-alls)
- i18n locale detection heuristics
- Sitemap correctness (hreflang, x-default, priority, lastmod, changefreq)
- CLI ergonomics (flags, error messages)

## What's likely out of scope

- Non-Next.js frameworks
- A config file format (flags are enough for a tool this size)
- Anything that requires a runtime dependency
