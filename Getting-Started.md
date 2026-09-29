Every way to install and call format-json-files 2.0.0, each run on 2026-09-29 against the published package on a scratch copy of a small folder. The package has no runtime dependencies and needs Node 20 or later.

## Install

```sh
npm install format-json-files
```

It installs one package: `npm install` added 1 package in the run. For the command line only, you can skip the install and run it from npm (see [Run it without installing](#run-it-without-installing)).

## The first call

Put this in `app.mjs` beside a `data` folder:

```js
import formatJsonFiles from 'format-json-files';

const report = formatJsonFiles('data');
console.log(report);
```

With `data/a.json` holding `{"b":1,"a":[1,2]}`, the run prints:

```console
$ node app.mjs
{ changed: [ 'data/a.json' ], unchanged: [], skipped: [] }
```

and `data/a.json` becomes:

```json
{
    "b": 1,
    "a": [
        1,
        2
    ]
}
```

That is 4 spaces, LF line breaks and no newline at the end of the file: the output of 1.0.6, kept on purpose. On Windows the report's paths use backslashes (`'data\\a.json'`). [API reference](API-Reference) explains the report and the options.

## CommonJS

`require` returns the function itself, as in 1.x:

```js
const formatJsonFiles = require('format-json-files');

console.log(formatJsonFiles('data', {indent: 2, sortKeys: true}));
```

```console
$ node app.cjs
{ changed: [ 'data/a.json' ], unchanged: [], skipped: [] }
```

`data/a.json` after, with 2 spaces and sorted keys:

```json
{
  "a": [
    1,
    2
  ],
  "b": 1
}
```

The function is also exported by name, in both module systems:

```js
import {formatJsonFiles} from 'format-json-files';

console.log(formatJsonFiles('config.json').changed);
```

```console
$ node app.mjs
[ 'config.json' ]
```

## TypeScript

The package ships declaration files for both builds, with the types `FormatOptions`, `FormatReport` and `SkippedFile`. This file compiled with TypeScript 6.0.3 under `--strict --module nodenext --moduleResolution nodenext`:

```ts
import formatJsonFiles, {type FormatOptions, type FormatReport} from 'format-json-files';

const options: FormatOptions = {indent: 2, check: true};
const report: FormatReport = formatJsonFiles('data', options);
console.log(report.changed.length);
```

The types catch a wrong option. Tabs are `'\t'`, not `'tab'` (that is the command line's spelling):

```ts
import formatJsonFiles from 'format-json-files';

formatJsonFiles('data', {indent: 'tab'});
```

```console
$ tsc --noEmit --strict --module nodenext --moduleResolution nodenext bad.ts
bad.ts(3,26): error TS2322: Type '"tab"' is not assignable to type 'number | "\t" | undefined'.
$ echo $?
2
```

Only `nodenext` was compiled in this run. The repository's consumer fixtures also compile against `node10`, `bundler` and CommonJS settings in CI.

## The command line

After `npm install`, the bin is `format-json-files`:

```console
$ npx format-json-files data
$ echo $?
0
```

It prints nothing when every file was formatted. [Commands](Commands) has every flag.

## Run it without installing

Each of these fetched `format-json-files@2.0.0` from the registry in a folder with no `package.json` above it, then formatted `data/a.json`:

```sh
npx --yes format-json-files@2.0.0 data
pnpm dlx format-json-files@2.0.0 data
yarn dlx format-json-files@2.0.0 data
bunx format-json-files@2.0.0 data
deno run --allow-read --allow-write npm:format-json-files@2.0.0 data
```

All five exited 0 and wrote the same bytes (run on Windows; `npx` also on Linux). `yarn dlx` prints its own install log first.

## pnpm

```sh
pnpm add format-json-files
pnpm exec format-json-files data
```

pnpm 10.34.5 (through corepack) installed it and `pnpm exec` ran the bin; `node app.mjs` from the first call printed the same report as under npm.

## yarn

Yarn 4 installs with Plug'n'Play and makes no `node_modules` folder, so plain `node` cannot find the package. Run scripts through `yarn node`:

```sh
yarn add format-json-files
yarn format-json-files data
yarn node app.mjs
```

With Yarn 4.18.1, `yarn format-json-files data` and `yarn node app.mjs` formatted the file; `node app.mjs` in the same project failed with `ERR_MODULE_NOT_FOUND` (`Cannot find package 'format-json-files'`). Yarn 1 was not tested.

## Bun

```sh
bun add format-json-files
bun app.mjs
bun x format-json-files data
```

Bun 1.4.2 ran `app.mjs`, the CommonJS `app.cjs` and the bin. Bun prints the report in its own layout, with double quotes and a trailing comma:

<!-- outputs: check -->
```text
{
  changed: [ "data\\a.json" ],
  unchanged: [],
  skipped: [],
}
```

(Windows run, so the path has a backslash.)

## Deno

Deno reads the package from npm with an `npm:` specifier and needs permission to read and write:

```js
import formatJsonFiles from 'npm:format-json-files@2.0.0';

console.log(formatJsonFiles('data'));
```

```console
$ deno run --allow-read --allow-write app.mjs
{ changed: [ "data\\a.json" ], unchanged: [], skipped: [] }
```

Without `--allow-write`, the file is reported as skipped and the process still exits 0:

```console
$ deno run --allow-read app.mjs
{
  changed: [],
  unchanged: [],
  skipped: [
    {
      path: "data\\a.json",
      reason: 'cannot write: NotCapable: Requires write access to "data\\a.json", run again with the --allow-write flag'
    }
  ]
}
$ echo $?
0
```

Without any permission, the call throws, because Deno does not let it look at the path:

```console
$ deno run app.mjs
error: Uncaught (in promise) Error: Invalid path
```

Deno 2.9.6 on Windows, which is why the paths have backslashes. Check `report.skipped` when you run under Deno.

## Node versions

Node 20 and later (`engines: >=20`). Every example on these pages ran on Node 24.18.0 and again on Node 20.20.2, on Windows 11 and on Linux (Ubuntu in WSL). The outputs matched except for the text of `JSON.parse` errors, which Node 24 ends with a line and column; see [Edge cases and errors](Edge-Cases-and-Errors#files-that-are-not-json). Node 22 and 26 were not run for these pages; CI tests the package on 20, 22, 24 and 26.
