The rules that decide what a file looks like afterwards, and whether it is written at all. With these a reader can predict the output for any file. Each rule has the run that shows it: the published 2.0.0, one fresh scratch folder per example, the file shown before and after.

## The promise

A file is written only when the result holds exactly the values the file held, and only when its bytes change. Everything else is left alone and reported. With default options the bytes written are 1.0.6's: the repository's golden suite checks this against a recording of the published 1.0.6.

## The default output

The output is `JSON.stringify(JSON.parse(text), null, 4)`: 4 spaces per level, LF line breaks, no newline at the end of the file. Empty objects and arrays stay on one line.

`a.json` before:

```json
{"name":"demo","list":[1,2,{"x":null}],"empty":{},"none":[]}
```

`format-json-files a.json`, then `a.json` is:

```json
{
    "name": "demo",
    "list": [
        1,
        2,
        {
            "x": null
        }
    ],
    "empty": {},
    "none": []
}
```

The file went from 60 bytes on one line to 140 bytes with LF line breaks and no final newline. Whitespace around the value goes too: a file holding two spaces, a line break, ` {"a":1} ` and two more line breaks became the usual three lines, 14 bytes.

A value that is not an object or array (`"text"`, `42`, `null`) is already in its formatted form, as are `[]` and `{}`; none of those files was written.

## Formatted files are not written

A file whose output would equal its bytes is not opened for writing, so its modification time stays. In a folder with `done.json` (already formatted), `raw.json` (`{"a":1}`) and `newline.json` (formatted, with a final newline):

```text
{
  changed: [ 'newline.json', 'raw.json' ],
  unchanged: [ 'done.json' ],
  skipped: []
}
```

`newline.json` changed because the default output has no final newline: it lost its last byte (15 bytes to 14). Pass `finalNewline: true` to keep one. Running the same call twice gives `changed` the first time and `unchanged` the second:

```text
{ changed: [ 'a.json' ], unchanged: [], skipped: [] }
{ changed: [], unchanged: [ 'a.json' ], skipped: [] }
```

## Numbers

A number is written the way `JSON.stringify` writes its double value. The text is not kept:

`numbers.json` before:

```json
{"int":1,"float":1.5,"trailing":1.0,"exp":1e5,"exp2":1E+2,"neg":-3,"small":0.1,"tiny":5e-324,"avogadro":6.02e23,"precise":0.1000000000000000055511151231257827,"safe":9007199254740991}
```

after:

```json
{
    "int": 1,
    "float": 1.5,
    "trailing": 1,
    "exp": 100000,
    "exp2": 100,
    "neg": -3,
    "small": 0.1,
    "tiny": 5e-324,
    "avogadro": 6.02e+23,
    "precise": 0.1,
    "safe": 9007199254740991
}
```

A number written with a fraction or an exponent is a floating-point number, and rounding it to the nearest double is what every JSON parser does, so `0.1000000000000000055` becomes `0.1`. A number written as a plain integer is treated as an id or a count: it must come back with the same digits. When it would not, or when a value would change in any other way, the whole file is left alone:

```console
$ format-json-files .
dup.json: duplicate key: "a"
e21.json: number cannot be kept exactly: 1000000000000000000000
exact.json: number cannot be kept exactly: 1152921504606846976
huge.json: number cannot be kept exactly: 1e400
id.json: number cannot be kept exactly: 12345678901234567890
negzero-float.json: number cannot be kept exactly: -0.0
negzero.json: number cannot be kept exactly: -0
tiny.json: number cannot be kept exactly: 1e-400
$ echo $?
1
```

| File | Content | Why it is left alone |
|---|---|---|
| `id.json` | `{"id":12345678901234567890}` | beyond 2^53: `JSON.stringify` would write `12345678901234567000` |
| `exact.json` | `{"n":1152921504606846976}` | 2^60 is an exact double, but `JSON.stringify` writes it as `1152921504606847000` |
| `e21.json` | `{"n":1000000000000000000000}` | would be written as `1e+21` |
| `negzero.json`, `negzero-float.json` | `-0`, `-0.0` | would be written as `0` |
| `huge.json` | `1e400` | beyond the double range: would be written as `null` |
| `tiny.json` | `1e-400` | underflows: would be written as `0` |
| `dup.json` | `{"a":1,"b":2,"a":3}` | a repeated key: only the last value would survive |

In the same folder `ok.json`, holding `{"x":6.02e23,"y":0.1000000000000000055,"z":0e5}`, was formatted to `6.02e+23`, `0.1` and `0`. Numbers up to 2^53 − 1 (`9007199254740991`) are always kept.

## Key order

By default keys keep the order `JSON.parse` gives them, which is the file's order except that keys that look like array indexes (`"2"`, `"10"`) come first, in numeric order. That is how JavaScript objects work, and 1.0.6 wrote the same.

`keys.json` before:

```json
{"b":1,"a":2,"10":3,"2":4,"B":5,"c":{"z":1,"y":2},"list":[3,1,2]}
```

`format-json-files keys.json` gives:

```json
{
    "2": 4,
    "10": 3,
    "b": 1,
    "a": 2,
    "B": 5,
    "c": {
        "z": 1,
        "y": 2
    },
    "list": [
        3,
        1,
        2
    ]
}
```

`format-json-files --sort-keys keys.json` sorts every object's keys by UTF-16 code unit, so `"10"` comes before `"2"`, and capitals before lower case. Arrays keep their order:

```json
{
    "10": 3,
    "2": 4,
    "B": 5,
    "a": 2,
    "b": 1,
    "c": {
        "y": 2,
        "z": 1
    },
    "list": [
        3,
        1,
        2
    ]
}
```

## Strings

Strings are written as `JSON.stringify` writes them: escapes that are not needed are dropped, and the characters themselves are written as UTF-8. Control characters, quotes, backslashes and tabs stay escaped.

`strings.json` before:

```json
{"slash":"a\/b","unicode":"\u00e9","control":"\u0001","tab":"a\tb","quote":"\"","emoji":"\ud83d\ude00","plain":"e-acute"}
```

after `format-json-files strings.json`, the file is:

```json
{
    "slash": "a/b",
    "unicode": "é",
    "control": "\u0001",
    "tab": "a\tb",
    "quote": "\"",
    "emoji": "😀",
    "plain": "e-acute"
}
```

The values are the same; only their spelling changed. A `\u2028` escape (the line separator) is written as the character itself: `{"sep":"\u2028"}` became these bytes, where `e2 80 a8` is U+2028 in UTF-8:

```text
bytes after: 7b 0a 20 20 20 20 22 73 65 70 22 3a 20 22 e2 80 a8 22 0a 7d
```

## Which files a folder walk picks

Given a folder, the walk formats every file whose name ends in `.json`, ignoring case, in the folder and every subfolder except those named `node_modules` or `.git`. On this tree:

```
lower.json  UPPER.JSON  Mixed.Json  .json  no-extension  data.txt  data.jsonc  data.json5  data.json.bak
data.geojson  dir.json/inner.json  with space.json  sub/deeper/deepest/leaf.json
node_modules/pkg/package.json  sub/node_modules/x.json  .git/config.json  .hidden/h.json
```

`format-json-files --check .` listed the files it would change:

```console
$ format-json-files --check .
.hidden/h.json
.json
Mixed.Json
UPPER.JSON
dir.json/inner.json
lower.json
sub/deeper/deepest/leaf.json
with space.json
$ echo $?
1
```

- Picked: any case of `.json`, a file named only `.json`, names with spaces, hidden folders, any depth.
- Not picked: `.jsonc`, `.json5`, `.geojson`, `.json.bak`, files without the extension.
- Not entered: `node_modules` and `.git` at any depth (`sub/node_modules` too). `ignore` or `--ignore` changes the list and `--no-ignore` empties it.
- A folder named `dir.json` is entered, never read as a file.
- Symbolic links named `*.json` are reported and not followed, and links to folders are not entered: see [Edge cases and errors](Edge-Cases-and-Errors#symbolic-links-junctions-and-hard-links).

A file given by path is formatted whatever its name: `format-json-files settings.txt .eslintrc` formatted both.

The files are processed in the order Node's `readdirSync` returns them, folder by folder; the package does not sort. The Linux run above is in byte order. The same run on Windows listed `.hidden\h.json`, `.json`, `dir.json\inner.json`, `lower.json`, `Mixed.Json` and so on, ignoring case, with backslashes.

## Line breaks and the byte order mark

- Line breaks: LF by default whatever the file had; `eol: 'crlf'` for CRLF; `eol: 'auto'` keeps CRLF for a file that had any CRLF. See [Edge cases and errors](Edge-Cases-and-Errors#crlf-line-breaks).
- A UTF-8 byte order mark is dropped and the file formatted. A formatted file that only differs by its mark is rewritten without it.
- The file is always written as UTF-8. A file that is not UTF-8 (Latin-1, UTF-16) is left alone.
