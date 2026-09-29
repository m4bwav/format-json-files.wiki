How the repository is built, tested and released. The maintainer's rules for anyone changing the code, people and AI agents alike, are in [AGENTS.md](https://github.com/m4bwav/format-json-files/blob/master/AGENTS.md); this page summarises them and adds what a run of the suite showed.

## Layout

| Path | What it holds |
|---|---|
| `src/format-json-files.ts` | The walk and the argument checks, in 1.0.6's order |
| `src/format.ts` | One file's bytes to formatted bytes, or the reason the file is left alone |
| `src/scan.ts` | The lossless check: plain integers written back with the same digits, no `-0`, no overflow or underflow, no duplicate keys |
| `src/serialize.ts` | The writer used for `sortKeys` |
| `src/index.ts`, `src/require.ts` | The ES module entry and the CommonJS entry (the function itself, carrying `.default`, `.formatJsonFiles` and the types) |
| `src/cli.ts` | The bin, built on `node:util`'s `parseArgs` |
| `test/golden/` | The recording of the published 1.0.6 (`1.0.6.json`), the script that made it and its fixture trees; never edited |
| `test/helpers/tree.js` | `makeTree()`: every test that writes builds its own tree under the system temporary folder |
| `ai-docs/` | The maintainer's notes: plan, decisions, log, handoff, and the notes on how this wiki was made |

Only `format-json-files.ts` and `cli.ts` touch the file system or the process.

## Build and test

```sh
npm ci
npm run build          # tsdown: dist/index.mjs, index.cjs, index.d.mts, index.d.cts, cli.mjs
npm test               # build, then node --test: golden, unit, walk, CLI and package-shape suites
npm run test:dist      # the same suites against the dist/ already built
npm run test:consumers # pack, install the tarball in a scratch project, run the ESM, CJS, type and bin fixtures
npm run coverage       # c8 over the suites; fails under 95% lines or 90% branches
npm run lint           # xo
npm run typecheck      # tsc --noEmit
npm run check          # publint, attw --pack . and npm pack --dry-run (build first)
```

The build needs Node 22.18 or later (tsdown); the built package and the tests run on Node 20 and later. `.npmrc` sets `min-release-age=3`, so an install resolves only versions published at least three days earlier.

On 2026-09-29, `npm test` on Windows 11 with Node 24.18.0 ran 145 tests: 141 passed, 4 were skipped and none failed. The four skipped tests need file symbolic links or POSIX folder modes, which Windows without developer mode does not give; CI runs them on Linux and macOS.

Every test that writes builds its own tree under `os.tmpdir()` and removes it afterwards. No test points the library or the bin at the repository or at any path it did not create.

## The golden suite

`test/golden/golden.test.js` replays the 45 recorded cases of 1.0.6 (33 library calls and 12 command-line runs) against both builds and the bin, on fresh copies of the same trees. Each difference from 1.0.6 is a named exception with its CHANGELOG line (E1 to E8 in the plan); a change that alters any other recorded result fails the suite. [Versions and upgrading](Versions-and-Upgrading#the-recording-of-106-replayed) has the same recording replayed against the published packages.

## CI

`.github/workflows/ci.yml` runs on every push to `master` and every pull request:

| Job | What it runs |
|---|---|
| lint and typecheck | xo, `tsc --noEmit`, `npm audit signatures`, `npm audit --omit=dev` (Node 24) |
| package shape and coverage | publint, attw, the pack list, c8 thresholds (Node 24) |
| test | every suite against both builds, then the consumer fixtures: Node 20, 22, 24 and 26 on Ubuntu, Node 24 on Windows and macOS |
| bun, deno | the consumer fixtures under the latest Bun and Deno 2.x |
| ci | passes only when every job above passed; the ruleset on `master` requires it |

Every job installs and builds on Node 24, then switches to its own Node line to run the tests.

## Releases

1. Update `CHANGELOG.md`, with the release date in the heading.
2. `npm version <version>`, then `git push --follow-tags`.
3. `release.yml` builds, tests and stages the publish through npm trusted publishing, with provenance; a separate job creates the GitHub Release.
4. The maintainer approves the staged version on npmjs.com with two-factor authentication. Nothing is published from a developer's machine.
5. `verify-published.yml` installs the published version from the registry and runs the checks on Node 20 to 26, three operating systems, Bun and Deno.

## This wiki

The pages are verified against the published package, not the repository. The script, the file-tree helper it uses, its saved outputs and the procedure for the next release are in the repository's `ai-docs/notes/` (`2026-09-29-github-wiki.md` explains them).
