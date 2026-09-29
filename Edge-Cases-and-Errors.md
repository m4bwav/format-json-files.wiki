What happens with odd files and odd paths, and every message the package prints. Each case ran against the published 2.0.0 on its own scratch copy of the files shown, in bash on Linux unless it says Windows. A file that is left alone is never opened for writing: its bytes and its modification time stay.

## Every skip reason

| Reason | When |
|---|---|
| `not valid JSON: <JSON.parse's message>` | The text is not JSON: comments, trailing commas, an empty file, anything else `JSON.parse` refuses |
| `not UTF-8` | The bytes are not valid UTF-8: Latin-1, UTF-16 with or without a byte order mark |
| `number cannot be kept exactly: <number>` | A plain integer that would be written with other digits, `-0`, or a number that overflows or underflows (see [Numbers](How-Files-Are-Formatted#numbers)) |
| `duplicate key: "<key>"` | A key appears twice in one object |
| `nested too deeply` | Writing the file overflowed the JavaScript stack |
| `symbolic link` | A symbolic link named `*.json` inside a folder being walked |
| `cannot read: <code>` | The file or folder could not be read (`EACCES`, or `ENOENT` for an entry removed during the walk) |
| `cannot write: <code>` | The file could not be written (`EPERM` on Windows, `EACCES` on Linux for a read-only file) |

A number or key longer than 40 characters is cut to 40 and ends with `…`:

```console
$ format-json-files .
key.json: duplicate key: "kkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkkk…
long.json: number cannot be kept exactly: 1111111111111111111111111111111111111111…
$ echo $?
1
```

## Files that are not JSON

Each of these files was left alone:

<!-- outputs: node>=24 -->
```console
$ format-json-files .
block-comment.json: not valid JSON: Expected ',' or '}' after property value in JSON at position 8 (line 1 column 9)
comments.json: not valid JSON: Expected property name or '}' in JSON at position 4 (line 2 column 3)
empty.json: not valid JSON: Unexpected end of JSON input
nan.json: not valid JSON: Unexpected token 'N', "{"a":NaN}" is not valid JSON
single-quotes.json: not valid JSON: Expected property name or '}' in JSON at position 1 (line 1 column 2)
trailing-comma-array.json: not valid JSON: Unexpected token ']', "[1,2,]" is not valid JSON
trailing-comma.json: not valid JSON: Expected double-quoted property name in JSON at position 7 (line 1 column 8)
truncated.json: not valid JSON: Expected ',' or ']' after array element in JSON at position 9 (line 1 column 10)
two-values.json: not valid JSON: Unexpected non-whitespace character after JSON at position 7 (line 1 column 8)
unquoted-key.json: not valid JSON: Expected property name or '}' in JSON at position 1 (line 1 column 2)
whitespace-only.json: not valid JSON: Unexpected end of JSON input
$ echo $?
1
```

| File | Content |
|---|---|
| `comments.json` | `{`, a line `// a comment`, `"a": 1`, `}` |
| `block-comment.json` | `{"a": 1 /* note */}` |
| `trailing-comma.json`, `trailing-comma-array.json` | `{"a":1,}`, `[1,2,]` |
| `single-quotes.json`, `unquoted-key.json` | `{'a':1}`, `{a:1}` |
| `empty.json`, `whitespace-only.json` | nothing; a space and a line break |
| `truncated.json`, `two-values.json`, `nan.json` | `{"a":[1,2`, `{"a":1}{"b":2}`, `{"a":NaN}` |

The message after `not valid JSON:` is `JSON.parse`'s own, so it depends on the Node version. Node 20.20.2 printed the same messages without the `(line N column M)` ending:

<!-- outputs: node<24 -->
```text
block-comment.json: not valid JSON: Expected ',' or '}' after property value in JSON at position 8
comments.json: not valid JSON: Expected property name or '}' in JSON at position 4
```

A file that is not JSON, named on the command line, is read and skipped the same way:

```console
$ format-json-files README.md data.csv
README.md: not valid JSON: Unexpected token '#', "# Title" is not valid JSON
data.csv: not valid JSON: Unexpected token 'a', "a,b
1,2" is not valid JSON
$ echo $?
1
```

The quoted text in these messages can hold a line break from the file, as `data.csv`'s does, so a `path: reason` line on stderr is not always one line.

## Encodings and the byte order mark

A UTF-8 byte order mark is dropped and the file is formatted. `bom.json` before: 10 bytes, a BOM and `{"a":1}`. After:

```json
{
    "a": 1
}
```

14 bytes, no BOM. A file that was already formatted but had a BOM is rewritten without it (17 bytes to 14). 1.0.6 could not parse a file with a BOM and skipped it.

Files that are not UTF-8 are left alone:

```console
$ format-json-files utf16.json
utf16.json: not UTF-8
$ echo $?
1
```

```console
$ format-json-files latin1.json
latin1.json: not UTF-8
$ echo $?
1
```

`utf16.json` was `{"a":1}` in UTF-16 LE with its byte order mark; `latin1.json` was `{"a":"é"}` with `é` as the single Latin-1 byte `E9`. 1.0.6 rewrote the Latin-1 file with `"�"` in place of the `é`.

## CRLF line breaks

By default every file is written with LF, whatever it had. `crlf.json` before (29 bytes, CRLF, final newline):

```json
{
  "a": 1,
  "b": [2]
}
```

after `format-json-files crlf.json` (42 bytes, LF, no final newline):

```json
{
    "a": 1,
    "b": [
        2
    ]
}
```

`format-json-files --eol auto --final-newline crlf.json` kept CRLF and the final line break (49 bytes). `--eol auto` writes CRLF for a file with at least one CRLF, even one that mixes CRLF and LF.

## Nesting

Arrays nested 5,000 and 10,000 deep were both skipped with `nested too deeply` on Node 24.18.0 and 20.20.2; a normal file in the same folder was formatted:

```text
{
  changed: [ 'after.json' ],
  unchanged: [],
  skipped: [
    { path: 'deep-10000.json', reason: 'nested too deeply' },
    { path: 'deep-5000.json', reason: 'nested too deeply' }
  ]
}
```

`JSON.parse` read both; writing them overflowed the stack. The limit depends on the Node version and the platform, and moved by a few levels from one run to the next. The deepest array nesting `format-json-files --check` formatted, rounded:

| Platform | Node 24.18.0 | Node 20.20.2 |
|---|---|---|
| Linux | about 4,450 | about 4,100 |
| Windows | about 4,770 | about 1,390 |

The README's "about 10,000 levels" is higher than any of these. Called in-process from a script the limits were close but not equal (about 4,380 and 4,100 on Linux, 4,750 and 1,390 on Windows). The lowest limit measured was on Windows with Node 20; macOS and Node 22 and 26 were not measured.

## Read-only files

```console
$ format-json-files .
locked.json: cannot write: EACCES
$ echo $?
1
```

`locked.json` (read-only, unformatted) was skipped and `open.json` beside it was formatted. `locked-done.json`, read-only but already formatted, is not in the output: it did not need writing, so its mode did not matter. On Windows the code is `EPERM`. Root can write a read-only file on Linux and macOS, so under `sudo` the file would be formatted (not tested).

`--check` never writes, so a read-only file that needs formatting is listed like any other:

```console
$ format-json-files --check .
locked.json
$ echo $?
1
```

## Symbolic links, junctions and hard links

A symbolic link named `*.json` inside a folder is reported and not followed. Its target, outside the folder here, was not written. A link given as the path is an invalid path:

```console
$ format-json-files inside
inside/link.json: symbolic link
$ echo $?
1
$ format-json-files inside/link.json
Error: Invalid path
  path: inside/link.json
$ echo $?
1
```

Windows without developer mode cannot create file symbolic links, so this case ran on Linux only.

A link to a folder is not entered during a walk, and given as the path it is an invalid path, but a path that goes through it is followed:

```console
$ format-json-files inside
$ echo $?
0
$ format-json-files inside/linked
Error: Invalid path
  path: inside/linked
$ echo $?
1
$ format-json-files inside/linked/o.json
$ echo $?
0
```

`inside/i.json` and `outside/o.json` changed: the first by the walk, the second by the last command. The same happened on Windows with a directory junction in place of the link.

A hard link is the file itself. `format-json-files a.json` rewrote it in place, so the other name for it, `elsewhere/same.json`, showed the change too (Windows run and Linux run).

## Folders

- A folder named `dir.json` is walked like any folder: `format-json-files dir.json` formatted `dir.json/inner.json`.
- An empty folder: nothing printed, exit 0.
- A folder the process cannot read is reported as `cannot read: EACCES` and the walk goes on. This run could not check it: WSL's view of the Windows disk ignores folder modes. The repository's walk test checks it on Linux in CI.

## Paths that do not exist

```console
$ format-json-files missing.json
Error: Invalid path
  path: missing.json
$ echo $?
1
$ format-json-files missing/
Error: Invalid path
  path: missing/
$ echo $?
1
```

The library throws `Error: Invalid path` for the same paths; [API reference](API-Reference#errors) lists every error it throws.

## Deno permissions

Under Deno, a missing `--allow-write` shows up as a skipped file, `cannot write: NotCapable: Requires write access to "data\a.json", run again with the --allow-write flag` (Windows run), and a missing `--allow-read` as `Error: Invalid path`. See [Getting started](Getting-Started#deno).
