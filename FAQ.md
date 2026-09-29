Short answers, each linking the page with the detail. The questions come from the issues, the README and what the verification runs turned up.

## Why was my file left alone?

format-json-files never writes a file it cannot keep exactly, and it lists every such file with a reason: on stderr from the command line, in `report.skipped` from the library. The reasons are `not valid JSON: ...`, `not UTF-8`, `number cannot be kept exactly: ...`, `duplicate key: ...`, `nested too deeply`, `symbolic link`, `cannot read: ...` and `cannot write: ...`. [Edge cases and errors](Edge-Cases-and-Errors) shows each one with the file that caused it.

## Why does the command exit 1 when every file I care about was formatted?

The exit code is 1 when any file was left alone, even if the rest were formatted, and with `--check` when any file would change. A folder with one broken file therefore fails the command. Fix or move the broken file, or pass the folders you want instead of their parent. [Commands](Commands#output-and-exit-codes) has the table.

## Does it read JSON with comments, JSON5 or trailing commas?

No. It parses with `JSON.parse`, so a comment, a trailing comma, single quotes or an unquoted key leave the file untouched with `not valid JSON: ...` and the parser's message. A folder walk never picks `.jsonc` or `.json5` files; a file named on the command line is parsed as JSON whatever its name.

## Can I pass a glob such as `**/*.json`?

The package does not expand globs. In bash the shell expands `data/*.json` before the command sees it, and `data/**/*.json` too once `shopt -s globstar` is on in bash. PowerShell and cmd pass the pattern through unchanged, and the command answers `Error: Invalid path`. Pass the folder instead: the walk already finds every `.json` file under it. See [Commands](Commands#globs).

## Which files does a folder walk pick?

Every file whose name ends in `.json` in any case (`UPPER.JSON`, `Mixed.Json`, a file named just `.json`), in every subfolder, hidden ones included, except folders named `node_modules` or `.git`. Folders whose names end in `.json` are entered, never formatted. [How files are formatted](How-Files-Are-Formatted#which-files-a-folder-walk-picks) has the full list from a run.

## Why is there no newline at the end of the file?

1.0.6 wrote none, and 2.0.0 keeps its output byte for byte by default. `--final-newline` (`finalNewline: true`) adds one. A file that ends with a newline is rewritten without it unless you pass the option, so decide once for a repository.

## Does it rewrite files that are already formatted?

No. A file whose formatted bytes equal its current bytes is not written, so its modification time stays and it appears under `unchanged`. 1.0.6 rewrote every file it matched.

## Why did `1.0` become `1` and `"\u00e9"` become `"é"`?

The output is what `JSON.stringify` writes for the parsed value. It does not keep the text of numbers or escapes, only their values. Numbers written as plain integers are the exception: if the digits would change, the file is left alone. [How files are formatted](How-Files-Are-Formatted#numbers) shows every number form.

## Why are keys like `"10"` and `"2"` moved to the top?

JavaScript objects list integer-like keys first, in numeric order, and `JSON.stringify` writes them that way. That is 1.0.6's order and the default. `--sort-keys` sorts every key by UTF-16 code unit instead, so `"10"` comes before `"2"` and `"B"` before `"a"`.

## How do I sort keys?

`format-json-files --sort-keys <path>`, or `{sortKeys: true}`. This was [issue #1](https://github.com/m4bwav/format-json-files/issues/1), answered in 2.0.0. Arrays keep their order.

## Does it follow symbolic links?

Not while walking a folder: a link named `*.json` is reported as `symbolic link` and neither it nor its target is written, and a link to a folder is not entered. A link passed as the path answers `Error: Invalid path`. A path that runs through a link to a folder (`linked/o.json`) is followed. 1.0.6 wrote through file links. See [Edge cases and errors](Edge-Cases-and-Errors#symbolic-links-junctions-and-hard-links).

## Is there an asynchronous or promise API?

No. `formatJsonFiles` is synchronous and reads each whole file into memory. The maintainer's notes list a promise-based API as a possible minor release, only if someone asks.

## Does it run in Deno and Bun?

Yes, both were run on Windows (Deno 2.9.6, Bun 1.4.2). Deno needs `--allow-read --allow-write`. With read permission only, the library returns a report whose `skipped` entry says `cannot write: NotCapable: ...` and the process still exits 0. With no permissions at all, the call throws `Error: Invalid path`, because Deno refuses to let it look at the path. See [Getting started](Getting-Started#deno).

## Why does `node app.mjs` fail after `yarn add`?

Yarn 4 installs with Plug'n'Play and makes no `node_modules` folder, so plain Node cannot find the package. Run `yarn node app.mjs`, or run the bin with `yarn format-json-files`. See [Getting started](Getting-Started#yarn).

## Why do the report's paths have backslashes on Windows?

The walk joins paths with Node's `path.join`, which uses the platform's separator: `data\a.json` on Windows, `data/a.json` on Linux and macOS. The pages show the Linux run. A relative path in gives relative paths out, and an absolute path gives absolute ones.

## In what order are files processed?

In the order Node's `readdirSync` returns each folder's entries, recursing into each subfolder as it comes; the package does not sort them. In the Linux run that was byte order (`Mixed.Json` before `dir.json` before `lower.json`); in the Windows run case was ignored. Sort the report yourself if the order matters.

## Can I format a file that is not named `.json`?

Yes, when you name it: a file given by path is formatted whatever its name (`settings.txt`, `.eslintrc`). Only the folder walk filters by name.

## Is 1.x still supported?

No. Versions 1.0.0 to 1.0.6 are deprecated on npm with the message "1.x can silently change data (big integers, duplicate keys, -0, 1e400) and depends on meow 5; use 2.x" (read 2026-09-29). [Versions and upgrading](Versions-and-Upgrading) covers the move.
