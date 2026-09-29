Every release, what changed for callers, and how to move from 1.x to 2.0.0, with the same files run through both versions side by side.

## Releases

| Version | Published (npm) | State on 2026-09-29 |
|---|---|---|
| 2.0.0 | 2026-09-27 | `latest` |
| 2.0.0-beta.2 | 2026-09-27 | prerelease, no dist-tag |
| 1.0.6 | 2018-12-24 | deprecated |
| 1.0.0 to 1.0.5 | 2018-12-24, all seven 1.x versions within one day | deprecated |

Versions 1.0.0 to 1.0.6 carry the deprecation message "1.x can silently change data (big integers, duplicate keys, -0, 1e400) and depends on meow 5; use 2.x". 1.0.6 still installs from npm (with meow 5.0.0) and runs on Node 24.18.0 and 20.20.2, as the side-by-side runs below show; 1.0.0 to 1.0.5 were not run. The package was downloaded 31 times from 2026-08-27 to 2026-09-25 (npm's download count, read 2026-09-26). The [CHANGELOG](https://github.com/m4bwav/format-json-files/blob/master/CHANGELOG.md) has 2.0.0's full list.

## 2.0.0 in one paragraph

With default options, 2.0.0 picks the files 1.0.6 picked and writes the bytes 1.0.6 wrote, for every file 1.0.6 could format without changing a value. What changed:

- files whose values would change are left alone and reported;
- the function returns a report instead of printing;
- formatted files are not rewritten;
- `node_modules` and `.git` are skipped, and the walk does not follow symbolic links;
- a byte order mark no longer stops a file;
- the command line exits 1 when a file is left alone.

It needs Node 20 or later and has no dependencies (1.x depended on meow 5).

## Moving from 1.x

1. **Node 20 or later.** 2.0.0's `engines` is `>=20`.
2. **Import by the package name.** `require('format-json-files')` still returns the function. Deep imports such as `format-json-files/index.js` do not resolve any more.
3. **Read the report.** 1.x returned `undefined` and printed problems with `console.log`. 2.0.0 prints nothing and returns `{changed, unchanged, skipped}`.
4. **Handle skipped files.** A file 1.x would have damaged is now left alone. Check `report.skipped`, or the command line's exit code, which is now 1 when a file was skipped.
5. **`node_modules` and `.git`.** 2.0.0 does not walk them. Pass `{ignore: []}` or `--no-ignore` to keep 1.x's walk.
6. **Scripts that run the command.** Exit code 1 now means a file was left alone. A script that relied on exit code 0 over files it could not parse needs to fix or exclude them.

## Side by side

The same scratch folders, run through 1.0.6 and 2.0.0 on Linux, Node 24.18.0.

### Files whose values would change

The folder holds `id.json` (`{"id":12345678901234567890}`), `dup.json` (`{"a":1,"a":2}`), `negzero.json` (`{"z":-0}`), `huge.json` (`{"x":1e400}`), `latin1.json` (`{"a":"é"}` in Latin-1), `bom.json` (a byte order mark and `{"a":1}`) and `done.json` (already formatted).

1.0.6 exited 0 and rewrote five of them with the loss:

| File | 1.0.6 wrote |
|---|---|
| `id.json` | `"id": 12345678901234567000` |
| `dup.json` | `"a": 2`, the first value gone |
| `negzero.json` | `"z": 0` |
| `huge.json` | `"x": null` |
| `latin1.json` | `"a": "�"`, the `é` replaced for good |

It could not read `bom.json`. It printed `Error processing target file: bom.json, skipping.` on stdout, followed by the parser's error. It also rewrote `done.json` with the same bytes, which changed its modification time.

2.0.0 on the same folder:

```console
$ format-json-files .
dup.json: duplicate key: "a"
huge.json: number cannot be kept exactly: 1e400
id.json: number cannot be kept exactly: 12345678901234567890
latin1.json: not UTF-8
negzero.json: number cannot be kept exactly: -0
$ echo $?
1
```

It formatted `bom.json` (dropping the mark), did not write `done.json`, and left the other five byte for byte.

### What the library returns

For a folder with `a.json` (`{"a":1}`) and `bad.json` (`{`), `console.log(formatJsonFiles('.'))` under 1.0.6 printed two lines from the library, then the return value:

<!-- outputs: node>=24 -->
```text
Error processing target file: bad.json, skipping.
Original Error: Error: Syntax Error processing file: `bad.json`. Triggering Error: SyntaxError: Expected property name or '}' in JSON at position 1 (line 1 column 2)
undefined
```

Under 2.0.0 it prints nothing itself, and the return value is:

<!-- outputs: node>=24 -->
```text
{
  changed: [ 'a.json' ],
  unchanged: [],
  skipped: [
    {
      path: 'bad.json',
      reason: "not valid JSON: Expected property name or '}' in JSON at position 1 (line 1 column 2)"
    }
  ]
}
```

On Node 20 both messages end at `position 1`.

### The command line

| Command | 1.0.6 | 2.0.0 |
|---|---|---|
| `format-json-files --sort-keys .` | `Error: Path argument not set`, with a stack trace, exit 1: meow read `.` as the flag's value, and the file was not written | sorts the keys of every file in `.`, exit 0 |
| `format-json-files a.json b.json` | formats `a.json` only, exit 0 | formats both |
| `format-json-files missing` | `Error: Invalid path` with a stack trace, exit 1 | `Error: Invalid path` and `  path: missing`, exit 1 |
| `format-json-files .` on a tree with `node_modules`, `.git` and `dist` | formats all four files, `node_modules/p/package.json` and `.git/c.json` included | formats `src/a.json` and `dist/b.json`; `--no-ignore` gives 1.0.6's walk |
| `format-json-files -h` | `Error: Path argument not set` | the help |
| `format-json-files --version` | `1.0.6` | `2.0.0` |

### Symbolic links

On Linux, where a normal user can create file links, 1.0.6 wrote through a link to a file outside the folder:

```console
$ format-json-files inside
$ echo $?
0
```

`inside/link.json` points at `../outside/target.json`, and `outside/target.json` changed from `{"a":1}` to the formatted form. 2.0.0 reports the link as `symbolic link`, exits 1 and writes nothing outside the folder ([Edge cases and errors](Edge-Cases-and-Errors#symbolic-links-junctions-and-hard-links)).

## The recording of 1.0.6, replayed

The repository keeps a recording of the published 1.0.6: 45 cases, 33 library calls and 12 command-line runs over the trees in `test/golden/capture-fixtures.cjs`, captured on Windows with Node 24.18.0 on 2026-09-26. On 2026-09-29 its capture script ran again, unchanged, against 1.0.6 installed from npm. Then it ran against 2.0.0 with two lines patched: the bin's path (`cli.js` became `dist/cli.mjs`) and the lookup of meow's version for the header (2.0.0 has no meow).

| Replay | Library throws | Library returns and prints | Files (bytes) | Exit status | stdout | stderr error lines |
|---|---|---|---|---|---|---|
| 1.0.6 today, Windows, Node 24 | 15 of 15 | 18 of 18 | 45 of 45 | 12 of 12 | 12 of 12 | 12 of 12 |
| 1.0.6 today, Windows, Node 20 | 15 of 15 | 17 of 18 | 45 of 45 | 12 of 12 | 12 of 12 | 12 of 12 |
| 1.0.6 today, Linux, Node 24 | 15 of 15 | 17 of 18 | 44 of 45 | 12 of 12 | 12 of 12 | 12 of 12 |
| 2.0.0, Windows and Linux, Node 24 and 20 | 15 of 15 | 0 of 18 | 39 of 45 | 8 of 12 | 6 of 12 | 10 of 12 |

1.0.6 today still matches its recording. The few differences come from where it ran, not from the package:

- on Node 20 the parser's message has no line and column (`dir-invalid`);
- on Linux a read-only file gives `EACCES` instead of `EPERM` (`dir-readonly`);
- on Linux the file link that Windows could not create exists, so 1.0.6 wrote through it to `target/real.json` (`dir-links`).

Every difference in 2.0.0's replay is a CHANGELOG entry:

| Cases | What differs | CHANGELOG |
|---|---|---|
| all 18 library calls that return | a report instead of `undefined`, nothing printed | "The function returns a report" |
| `dir-shapes`, `dir-twice` | `big-float.json`, `big-integer.json`, `duplicate-keys.json`, `negative-zero.json` left as they were | "Files whose rewrite would change a value are left untouched" |
| `dir-invalid` | `bom.json` formatted, `latin1.json` left alone | "A file that starts with a UTF-8 byte order mark is formatted"; the not-UTF-8 entry |
| `dir-names` | `node_modules/pkg/package.json` and `.git/config.json` not written | "The walk does not enter directories named `node_modules` or `.git`" |
| `cli-two-paths` | `one.txt` formatted too | "The command-line tool takes several paths" |
| `cli-unknown-flag` (`--sort-keys .`) | `one.json` formatted, no error | "The command-line tool reads its flags strictly" |
| `cli-directory`, `cli-invalid-file`, `cli-relative-dot` | exit 1 instead of 0; the skip line moves from stdout to stderr | "prints each skipped file on stderr ... and exits 1" |
| `cli-short-flag` (`-h`) | the help, exit 0 | "`-h` is now help" |
| `cli-help`, `cli-version` | the new help text; `2.0.0` | `--help` and `--version` without meow |

The 15 argument errors (`Path argument not set`, `Target path argument is not a string`, `Invalid path`) are identical in every replay.
