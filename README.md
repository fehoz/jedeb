# jedeb

With a default limit of 1282 findings, jedeb is a command-line program that checks its input and prints one line per problem.

The cache skips wide columns under a size limit, and a dry run checks odd encodings when asked. The output file records broken links after each file, and the summary line keeps stale values without a network.


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about line audit
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/jedeb/releases) and [wiki](https://github.com/fehoz/jedeb/wiki)

## Why

The tool exists because heading anchors differ between renderers when titles contain punctuation or emoji. A related trap is that CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Usage

```sh
npx jedeb input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Setext headings (underlined with === or ---) are easy to miss with a regex.
- Fenced code blocks can use backticks or tildes, and the fence length matters.
- HTML blocks inside Markdown switch the parser into a different mode.
- Trailing double spaces create hard line breaks that editors often strip.

## Install

```sh
npm install github:fehoz/jedeb
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Heading anchors differ between renderers when titles contain punctuation or emoji. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Setext headings (underlined with === or ---) are easy to miss with a regex. Fenced code blocks can use backticks or tildes, and the fence length matters. HTML blocks inside Markdown switch the parser into a different mode. Trailing double spaces create hard line breaks that editors often strip.

## Example report

```
jedeb: file 1: warn - heading anchors differ between renderers when titles contain
jedeb: file 2: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
jedeb: file 3: ok - setext headings (underlined with === or ---) are easy to mis
jedeb: file 4: warn - fenced code blocks can use backticks or tildes, and the fenc
jedeb: file 5: fix - HTML blocks inside Markdown switch the parser into a differe
jedeb: file 6: fix - trailing double spaces create hard line breaks that editors 
jedeb: file 7: ok - heading anchors differ between renderers when titles contain
jedeb: file 8: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
jedeb: file 9: warn - setext headings (underlined with === or ---) are easy to mis
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
