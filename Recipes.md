Real tasks, each run as shown against the published 2.0.0 on a scratch folder (bash on Linux). Where a recipe writes files, the file before and after is on the page.

## Check formatting in CI

`--check` writes nothing, prints the files that would change and exits 1 if there are any:

```console
$ format-json-files --check config
config/app.json
$ echo $?
1
```

In a GitHub Actions job the step is one line. The step itself was not run in a workflow, only its command.

```yaml
- run: npx format-json-files --check config
```

`--check` also exits 1 for a file it cannot format at all, and lists it on stderr, so a broken JSON file fails the job too.

## npm scripts for formatting and checking

The `package.json` below keeps the same options in both scripts; with different ones, `check:json` would report files that `format:json` just wrote.

```json
{
  "name": "my-app",
  "private": true,
  "scripts": {
    "format:json": "format-json-files --sort-keys --indent 2 --final-newline config",
    "check:json": "format-json-files --check --sort-keys --indent 2 --final-newline config"
  }
}
```

```console
$ npm run --silent check:json
config/app.json
$ echo $?
1
$ npm run --silent format:json
$ echo $?
0
$ npm run --silent check:json
$ echo $?
0
```

`config/app.json` went from `{"port":8080,"host":"localhost"}` to:

```json
{
  "host": "localhost",
  "port": 8080
}
```

with a final newline. Run with npm 11.16.0 on Linux and on Windows.

## Only the files changed in git

Pass the changed files to the command with `xargs -r`:

```console
$ git status --short
 M a.json
$ echo $?
0
$ git diff --name-only --diff-filter=d -- '*.json' | xargs -r format-json-files
$ echo $?
0
$ git diff --stat
 a.json | 4 +++-
 1 file changed, 3 insertions(+), 1 deletion(-)
$ echo $?
0
```

`b.json`, unchanged in git, was not touched. The `-r` matters: without it, `xargs` runs the command once with no arguments when nothing changed, and that is an error:

```console
$ printf "" | xargs format-json-files
Error: Path argument not set
$ echo $?
123
```

`--diff-filter=d` leaves out deleted files, which would otherwise be `Invalid path`. `-r` is an option of GNU xargs, which the run used; macOS was not tested.

## Translation files with sorted keys

The request in [issue #1](https://github.com/m4bwav/format-json-files/issues/1): sort the keys of files downloaded from a translation service.

```console
$ format-json-files --sort-keys ./my-folder/my-file.json
$ echo $?
0
```

`my-file.json` before:

```json
{"welcome":"Welcome","about":"About","nav":{"home":"Home","back":"Back"}}
```

after:

```json
{
    "about": "About",
    "nav": {
        "back": "Back",
        "home": "Home"
    },
    "welcome": "Welcome"
}
```

## Match an .editorconfig with 2 spaces and a final newline

```console
$ format-json-files --indent 2 --final-newline --eol auto .
$ echo $?
0
```

`--eol auto` keeps CRLF in the files that have it (`win.json`, `{"b":2}` and CRLF, came out with CRLF) and writes LF elsewhere. `a.json` became:

```json
{
  "a": [
    1
  ]
}
```

with a final newline.

## Several folders from a build script

The library returns a report per call, so a script can format several folders and fail once at the end:

```js
import formatJsonFiles from 'format-json-files';

const folders = ['config', 'locales'];
const skipped = [];
for (const folder of folders) {
  const report = formatJsonFiles(folder, {indent: 2, finalNewline: true});
  console.log(`${folder}: ${report.changed.length} changed, ${report.unchanged.length} unchanged`);
  skipped.push(...report.skipped);
}

for (const {path, reason} of skipped) {
  console.error(`${path}: ${reason}`);
}

process.exitCode = skipped.length > 0 ? 1 : 0;
```

With `locales/fr.json` holding a repeated key:

```console
$ node format-json.mjs
config: 1 changed, 0 unchanged
locales: 1 changed, 0 unchanged
locales/fr.json: duplicate key: "hi"
$ echo $?
1
```

`locales/fr.json` was left as it was.

## A formatting test

`check: true` turns the library into a test: nothing is written, and the report says what is wrong.

```js
import formatJsonFiles from 'format-json-files';

const {changed, skipped} = formatJsonFiles('.', {check: true});
for (const file of changed) {
  console.log(`not formatted: ${file}`);
}

for (const {path, reason} of skipped) {
  console.log(`cannot format: ${path} (${reason})`);
}

if (changed.length > 0 || skipped.length > 0) {
  process.exitCode = 1;
}
```

```console
$ node check-json.mjs
not formatted: a.json
cannot format: c.json (duplicate key: "c")
$ echo $?
1
```

`b.json`, already formatted, was not listed, and no file was written.

## Code written for 1.x

`paths.forEach(formatJsonFiles)` still works: `forEach` passes an index as the second argument, and a second argument that is not an object is ignored. Both files were formatted in the run. Read the return value to see what happened; 2.0.0 prints nothing.
