The `format-json-files` command: its help text, every flag, the exit codes and real runs. Each transcript below is the published 2.0.0 run in bash on Linux, on a fresh scratch folder, with stdout and stderr in the order they were written. Windows prints the same with `\` in paths.

## Usage

```console
$ format-json-files --help

  Format JSON files in place: one file, or every .json file in a directory
  and its subdirectories.

  Usage
    $ format-json-files [options] <path> [<path> ...]

  Options
    --indent <n|tab>     Spaces per level, 0 to 10, or "tab" (default 4)
    --sort-keys          Sort object keys, at every level
    --check              Write nothing; list the files that would change
    --final-newline      End each file with a line break
    --eol <lf|crlf|auto> Line breaks to write (default lf; auto keeps each file's)
    --ignore <name>      A directory name not to enter; repeatable. Replaces
                         the default list (node_modules and .git)
    --no-ignore          Enter every directory, node_modules and .git too
    -h, --help           Show this help
    -v, --version        Show the version

  A file is left alone, and listed on stderr, when it is not valid UTF-8 JSON,
  when rewriting it would change a value (a number that cannot be kept
  exactly, a duplicate key), or when it is a symbolic link.

  Exit codes
    0  every file was formatted or already formatted
    1  a file was left alone, --check found a file to change, or bad arguments

  Example
    $ format-json-files ./data

$ echo $?
0
```

```console
$ format-json-files --version
2.0.0
$ format-json-files -v
2.0.0
```

`--help` wins over everything else on the line: `format-json-files --help a.json` prints the help and leaves `a.json` alone.

## Output and exit codes

| What happened | stdout | stderr | Exit code |
|---|---|---|---|
| Every file formatted or already formatted | nothing | nothing | 0 |
| A file left alone | nothing | `path: reason`, one line per file | 1 |
| `--check`, a file would change | the file's path, one per line | nothing | 1 |
| `--check`, nothing would change | nothing | nothing | 0 |
| A path that is missing or is a symbolic link | nothing | `Error: Invalid path` and `  path: <path>` | 1 |
| No path at all | nothing | `Error: Path argument not set` | 1 |
| A bad flag or value | nothing | `error: ...` and `Run format-json-files --help for the usage.` | 1 |

The other paths on the line still run after a missing one; the exit code is 1 if any of them failed.

## Paths

### A folder

`data` holds `a.json` (`{"b":1,"a":[1,2]}`), `nested/b.json` (`{"ok":true}`), `c.json` (already formatted) and `readme.txt`:

```console
$ format-json-files data
$ echo $?
0
```

`data/a.json` and `data/nested/b.json` changed; `data/c.json` was not written (its modification time stayed) and `readme.txt` was not read. `data/a.json` after:

```json
{
    "b": 1,
    "a": [
        1,
        2
    ]
}
```

### A file

`format-json-files data/a.json` formats that file only. A file given by path is formatted whatever its name:

```console
$ format-json-files settings.txt .eslintrc
$ echo $?
0
```

Both changed; `.eslintrc` became:

```json
{
    "rules": {}
}
```

### Several paths

Files and folders mix freely: `format-json-files a.json more other` formatted `a.json`, `more/b.json` and `other/c.json`. 1.0.6 ignored every path after the first.

### Globs

The command does not expand globs. In bash the shell does it before the command runs, so this formats `data/a.json` and `data/c.json` but not `data/nested/b.json`:

```console
$ format-json-files data/*.json
$ echo $?
0
```

With `globstar` on, `**` reaches subfolders:

```console
$ shopt -s globstar
$ format-json-files data/**/*.json
$ echo $?
0
```

That formatted `data/a.json` and `data/nested/b.json`. A quoted pattern reaches the command as it is, and it is not a path:

```console
$ format-json-files 'data/*.json'
Error: Invalid path
  path: data/*.json
$ echo $?
1
```

PowerShell passes the pattern unexpanded too (Windows run, PowerShell 7.6.6):

```text
PS> format-json-files data/*.json
Error: Invalid path
  path: data/*.json
PS> $LASTEXITCODE
1
```

In PowerShell or cmd, pass the folder (`format-json-files data`) and let the walk find the files. cmd was not tested.

### A path that starts with a dash

Put `--` before it:

```console
$ format-json-files -- -odd.json
$ echo $?
0
```

## Flags

### --check

Writes nothing and lists, on stdout, the files that would change:

```console
$ format-json-files --check data
data/a.json
data/nested/b.json
$ echo $?
1
```

When every file is formatted it prints nothing and exits 0. A file that cannot be formatted is listed on stderr in the same run:

```console
$ format-json-files --check .
bad.json: not valid JSON: Unexpected end of JSON input
a.json
$ echo $?
1
```

### --sort-keys and --indent

```console
$ format-json-files --sort-keys --indent 2 config.json
$ echo $?
0
```

`config.json` before and after:

```json
{"z":1,"a":{"y":2,"b":3}}
```

```json
{
  "a": {
    "b": 3,
    "y": 2
  },
  "z": 1
}
```

`--indent tab` indents with tabs and `--indent 0` writes everything on one line: `{ "a" : [ 1 , 2 ] }` became `{"a":[1,2]}`. Flags may come after the paths: `format-json-files a.json --sort-keys` sorted `a.json`.

### --final-newline and --eol

`--final-newline` ends the file with one line break (`{"a":1}` became 15 bytes instead of 14). `--eol crlf --final-newline` wrote CRLF line breaks with a CRLF at the end (18 bytes). `--eol auto` keeps CRLF for a file that had any CRLF and writes LF for the rest: in one run, `crlf.json` (`{"a":1,` CRLF `"b":2}`) came out with CRLF and `lf.json` with LF.

### --ignore and --no-ignore

On a tree with `src/a.json`, `dist/b.json`, `node_modules/p/package.json` and `.git/c.json`:

```console
$ format-json-files --check --ignore dist .
.git/c.json
node_modules/p/package.json
src/a.json
$ echo $?
1
```

`--ignore` replaces the default list, so `node_modules` and `.git` are walked again. Repeat it to name several folders:

```console
$ format-json-files --check --ignore dist --ignore node_modules .
.git/c.json
src/a.json
$ echo $?
1
```

`--no-ignore` walks everything:

```console
$ format-json-files --check --no-ignore .
.git/c.json
dist/b.json
node_modules/p/package.json
src/a.json
$ echo $?
1
```

## Files left alone

```console
$ format-json-files .
bad.json: not valid JSON: Unexpected end of JSON input
id.json: number cannot be kept exactly: 12345678901234567890
$ echo $?
1
```

`good.json` in the same folder was formatted. [Edge cases and errors](Edge-Cases-and-Errors#every-skip-reason) lists every reason.

## Usage errors

Each of these printed its message and the hint on stderr, wrote nothing and exited 1:

```console
$ format-json-files --nope .
error: Unknown option '--nope'. To specify a positional argument starting with a '-', place it at the end of the command after '--', as in '-- "--nope"
Run format-json-files --help for the usage.
$ echo $?
1
```

| Command | Message |
|---|---|
| `format-json-files --indent 11 .` | `error: --indent takes 0 to 10 or "tab", not "11"` |
| `format-json-files --indent x .` | `error: --indent takes 0 to 10 or "tab", not "x"` |
| `format-json-files --indent` | `error: Option '--indent <value>' argument missing` |
| `format-json-files --eol cr .` | `error: --eol takes lf, crlf or auto, not "cr"` |
| `format-json-files --check=yes .` | `error: Option '--check' does not take an argument` |
| `format-json-files -x .` | `error: Unknown option '-x'. To specify a positional argument starting with a '-', place it at the end of the command after '--', as in '-- "-x"` |

A negative number after `--indent` reads as a flag:

```console
$ format-json-files --indent -1 .
error: Option '--indent' argument is ambiguous.
Did you forget to specify the option argument for '--indent'?
To specify an option argument starting with a dash use '--indent=-XYZ'.
Run format-json-files --help for the usage.
$ echo $?
1
```

and `--indent=-1` gives `error: --indent takes 0 to 10 or "tab", not "-1"`. The `Unknown option` and `argument missing` messages come from Node's `util.parseArgs`; they were the same on Node 20.20.2 and 24.18.0.

### No path, or a missing one

```console
$ format-json-files
Error: Path argument not set
$ echo $?
1
```

```console
$ format-json-files missing a.json
Error: Invalid path
  path: missing
$ echo $?
1
```

`a.json` was still formatted. 1.0.6 printed these errors with a stack trace; 2.0.0 prints the error line and the path only.
