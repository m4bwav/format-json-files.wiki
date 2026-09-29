Everything the package exports, every option and every error, as 2.0.0 ships them. Every example ran against the published 2.0.0 on a fresh scratch folder; the outputs are from the Linux run (Windows prints the same with `\` in paths).

## Exports

| Export | ES module | CommonJS | Since |
|---|---|---|---|
| `formatJsonFiles(path, options?)` | default export and named export `formatJsonFiles` | `require('format-json-files')` is the function; it also has `.default` and `.formatJsonFiles`, both the same function | 1.0.0 (options, the report and the named export: 2.0.0) |
| `FormatOptions` | type | type | 2.0.0 |
| `FormatReport` | type | type | 2.0.0 |
| `SkippedFile` | type | type | 2.0.0 |

The run listed the runtime exports of both builds as `default` and `formatJsonFiles`. It also checked that `require(...).default === require(...)` and `require(...).formatJsonFiles === require(...)` are true, and that the ES module's default and named exports are the same function. The ES module and CommonJS builds are two copies of the code; both gave the same report on the same tree.

The package has an `exports` map, so only the package name resolves (`format-json-files`, plus `format-json-files/package.json`). A deep import such as `format-json-files/index.js`, which worked with 1.x, does not.

## formatJsonFiles(path, options?)

```ts
function formatJsonFiles(path: string, options?: FormatOptions): FormatReport;
```

When `path` is a file, it formats that file, whatever its name. When `path` is a folder, it formats every file whose name ends in `.json` (any case) in that folder and its subfolders, skipping folders named in `ignore`. It works synchronously and writes each file in place. A file whose formatted bytes equal its current bytes is not written.

### The report

```ts
type FormatReport = {
  changed: string[];      // files rewritten; with check: true, the files that would be
  unchanged: string[];    // files already formatted, not written
  skipped: SkippedFile[]; // files left alone
};

type SkippedFile = {path: string; reason: string};
```

With a folder `data` holding `raw.json` (`{"b":1,"a":[1,2]}`), `done.json` (already formatted), `id.json` (`{"id":12345678901234567890}`) and `notes.md`:

```js
console.log(formatJsonFiles('data'));
```

prints:

```text
{
  changed: [ 'data/raw.json' ],
  unchanged: [ 'data/done.json' ],
  skipped: [
    {
      path: 'data/id.json',
      reason: 'number cannot be kept exactly: 12345678901234567890'
    }
  ]
}
```

`notes.md` is not in the report: the walk only looks at `.json` names. The paths are built from the path you pass with `path.join`, so a relative path gives relative paths and an absolute path absolute ones. On Windows the separator is `\`. Within a folder the order is the order Node's `readdirSync` returned; the package does not sort. Every skip reason is listed in [Edge cases and errors](Edge-Cases-and-Errors#every-skip-reason).

## Options

The defaults reproduce 1.0.6's output: 4 spaces, LF, no final newline, keys in `JSON.stringify` order.

| Option | Type | Default | What it does | Since |
|---|---|---|---|---|
| `indent` | integer 0 to 10, or `'\t'` | `4` | Spaces per level; `0` writes everything on one line; `'\t'` indents with tabs | 2.0.0 |
| `sortKeys` | boolean | `false` | Sorts object keys at every level by UTF-16 code unit; arrays keep their order | 2.0.0 |
| `check` | boolean | `false` | Writes nothing; `changed` lists the files that would be rewritten | 2.0.0 |
| `finalNewline` | boolean | `false` | Ends each file with a line break | 2.0.0 |
| `eol` | `'lf'`, `'crlf'` or `'auto'` | `'lf'` | Line breaks to write; `'auto'` writes CRLF when the file had at least one CRLF, LF otherwise | 2.0.0 |
| `ignore` | array of folder names | `['node_modules', '.git']` | Folder names the walk does not enter; a list replaces the default, `[]` enters everything | 2.0.0 |

Unknown option names are ignored. A second argument that is not an object (a number, a string, `null`) is ignored too, as 1.x ignored it, so `paths.forEach(formatJsonFiles)` still works although `forEach` passes the index.

Each option below was run on a file `a.json` holding `{"b":1,"a":[1,{"c":null}],"s":"x"}`.

### indent

`formatJsonFiles('a.json', {indent: 2})` writes:

```json
{
  "b": 1,
  "a": [
    1,
    {
      "c": null
    }
  ],
  "s": "x"
}
```

`{indent: '\t'}` writes the same with one tab per level. `{indent: 0}` on `{ "b": 1, "a": [ 1, { "c": null } ] }` writes:

```json
{"b":1,"a":[1,{"c":null}]}
```

### sortKeys

`{sortKeys: true}` writes:

```json
{
    "a": [
        1,
        {
            "c": null
        }
    ],
    "b": 1,
    "s": "x"
}
```

[How files are formatted](How-Files-Are-Formatted#key-order) shows the order for keys that look like numbers and for capitals.

### check

With a folder of `raw.json` (unformatted), `done.json` (formatted) and `bad.json` (`{`):

```js
console.log(formatJsonFiles('.', {check: true}));
```

<!-- outputs: node>=24 -->
```text
{
  changed: [ 'raw.json' ],
  unchanged: [ 'done.json' ],
  skipped: [
    {
      path: 'bad.json',
      reason: "not valid JSON: Expected property name or '}' in JSON at position 1 (line 1 column 2)"
    }
  ]
}
```

No file was written. On Node 20 the reason ends at `position 1`: the message is `JSON.parse`'s, and Node 24 adds the line and column.

### finalNewline and eol

`{finalNewline: true}` adds one line break at the end (100 bytes instead of 99 for the sample). `{eol: 'crlf'}` writes CRLF between lines (108 bytes, no final newline unless `finalNewline` is set too).

`{eol: 'auto', finalNewline: true}` on three files, each reformatted:

| File before | Written with |
|---|---|
| `crlf.json`, CRLF only | CRLF, final newline |
| `lf.json`, LF only | LF, final newline |
| `mixed.json`, one CRLF and one LF | CRLF, final newline |

### ignore

On a tree with `src/a.json`, `dist/b.json`, `node_modules/p/package.json` and `.git/c.json`, each call with `check: true`:

| `ignore` | `changed` |
|---|---|
| not set | `[ 'dist/b.json', 'src/a.json' ]` |
| `['dist']` | `[ '.git/c.json', 'node_modules/p/package.json', 'src/a.json' ]` |
| `['node_modules', '.git', 'dist']` | `[ 'src/a.json' ]` |
| `[]` | `[ '.git/c.json', 'dist/b.json', 'node_modules/p/package.json', 'src/a.json' ]` |

A list replaces the default, so `['dist']` walks into `node_modules` and `.git`; repeat the defaults to keep them. The names match whole folder names at any depth, and only folders: `ignore` never skips a file. An ignored name given as the path itself is still walked: `formatJsonFiles('node_modules', {check: true})` found `node_modules/p/package.json`.

## Errors

The function throws only for its arguments. A problem with one file never throws; the file goes in `skipped`. The arguments are checked in this order: the path is set, the path is a string, the options are valid, the path exists. Each of these calls threw as shown:

```text
formatJsonFiles()
  Error: Path argument not set
formatJsonFiles('')
  Error: Path argument not set
formatJsonFiles(null)
  Error: Path argument not set
formatJsonFiles(123)
  TypeError: Target path argument is not a string
formatJsonFiles(['a.json'])
  TypeError: Target path argument is not a string
formatJsonFiles('missing')
  Error: Invalid path
formatJsonFiles('missing.json')
  Error: Invalid path
formatJsonFiles('a.json', {indent: 11})
  TypeError: The indent option must be an integer from 0 to 10, or '\t'
formatJsonFiles('a.json', {indent: '2'})
  TypeError: The indent option must be an integer from 0 to 10, or '\t'
formatJsonFiles('a.json', {indent: 2.5})
  TypeError: The indent option must be an integer from 0 to 10, or '\t'
formatJsonFiles('a.json', {indent: 'tab'})
  TypeError: The indent option must be an integer from 0 to 10, or '\t'
formatJsonFiles('a.json', {sortKeys: 'yes'})
  TypeError: The sortKeys option must be a boolean
formatJsonFiles('a.json', {check: 1})
  TypeError: The check option must be a boolean
formatJsonFiles('a.json', {finalNewline: null})
  TypeError: The finalNewline option must be a boolean
formatJsonFiles('a.json', {eol: 'CRLF'})
  TypeError: The eol option must be 'lf', 'crlf' or 'auto'
formatJsonFiles('a.json', {ignore: 'dist'})
  TypeError: The ignore option must be an array of directory names
formatJsonFiles('a.json', {ignore: [1]})
  TypeError: The ignore option must be an array of directory names
formatJsonFiles('missing', {indent: 11})
  TypeError: The indent option must be an integer from 0 to 10, or '\t'
formatJsonFiles('a.json', {check: true, unknown: 1})
  returned { changed: [ 'a.json' ], unchanged: [], skipped: [] }
formatJsonFiles('a.json', 'ignored')
  returned { changed: [ 'a.json' ], unchanged: [], skipped: [] }
```

`Invalid path` also answers a symbolic link given as the path, and a path the process may not look at (Deno without `--allow-read`). The messages of `Path argument not set`, `Target path argument is not a string` and `Invalid path` are 1.0.6's, word for word.

## Types

```ts
type FormatOptions = {
  indent?: number | '\t';
  sortKeys?: boolean;
  check?: boolean;
  finalNewline?: boolean;
  eol?: 'lf' | 'crlf' | 'auto';
  ignore?: readonly string[];
};
```

Both builds carry these declarations (`index.d.mts` and `index.d.cts`); in the CommonJS one the types sit on the function's namespace. This run compiled the ES module form under `nodenext` ([Getting started](Getting-Started#typescript)); the repository's consumer fixtures compile the CommonJS forms in CI.
