format-json-files rewrites JSON files in place: one file, or every `.json` file in a folder and its subfolders, as a library call or from the command line. It never writes a file it cannot keep exactly. A file with a 20-digit id, a repeated key or bytes that are not UTF-8 is left alone and reported. It can sort keys and check a tree in CI without writing. It is not a validator, a linter or a JSON5 reader, and it makes no network requests: its output is the files on your disk.

```sh
npm install format-json-files
```

`data/settings.json` before:

```json
{"name":"demo","tags":["a","b"],"size":3}
```

```console
$ format-json-files data
$ echo $?
0
```

`data/settings.json` after (4 spaces, LF, no newline at the end; `data/notes.txt` in the same folder was not touched):

```json
{
    "name": "demo",
    "tags": [
        "a",
        "b"
    ],
    "size": 3
}
```

From JavaScript, with a folder holding `settings.json`, an already formatted `done.json` and a broken `broken.json`:

```js
import formatJsonFiles from 'format-json-files';

console.log(formatJsonFiles('data'));
```

```text
{
  changed: [ 'data/settings.json' ],
  unchanged: [ 'data/done.json' ],
  skipped: [
    {
      path: 'data/broken.json',
      reason: 'not valid JSON: Unexpected end of JSON input'
    }
  ]
}
```

Every example in this wiki ran against the published 2.0.0 on 2026-09-29, each on its own scratch copy of the files shown, on Linux and Windows with Node 24.18.0 and 20.20.2 (pnpm, yarn, Bun and Deno on Windows only). Outputs are from the Linux run unless a page says otherwise; Windows prints `\` in paths.

## Pages

- [Getting started](Getting-Started): install with npm, pnpm, yarn, Bun or Deno, run it without installing, ES modules, CommonJS and TypeScript.
- [API reference](API-Reference): the function, the report, every option and every error it throws.
- [How files are formatted](How-Files-Are-Formatted): the exact output, which files are written, numbers, key order, strings, and which files a folder walk picks.
- [Commands](Commands): the help text, every flag, exit codes, globs and usage errors.
- [Edge cases and errors](Edge-Cases-and-Errors): comments, trailing commas, empty files, byte order marks, CRLF, encodings, read-only files, links and missing paths.
- [Recipes](Recipes): CI checks, npm scripts, changed files in git, translation files, build scripts.
- [Versions and upgrading](Versions-and-Upgrading): the releases, moving from 1.x, and 1.0.6 and 2.0.0 side by side.
- [FAQ](FAQ): short answers to the usual questions.
- [Development](Development): building, testing, CI and releases.

## Elsewhere

- [README](https://github.com/m4bwav/format-json-files#readme) and [CHANGELOG](https://github.com/m4bwav/format-json-files/blob/master/CHANGELOG.md)
- [npm](https://www.npmjs.com/package/format-json-files)
- [Issues](https://github.com/m4bwav/format-json-files/issues)

The current version is 2.0.0, published on 2026-09-27.
