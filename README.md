# pewuw

I wrote pewuw after the third time fiscal quarter in dates and durations broke a release; it is one TypeScript file.

pewuw - fiscal quarter for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/pewuw/releases) and [wiki](https://github.com/gomyx/pewuw/wiki)

## Motivation

It is easy to assume this is solved. It is not: the IANA time zone database changes several times a year, while adding a month to January 31 has no single right answer.

## Getting it

```sh
npm install github:gomyx/pewuw
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx pewuw sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- Leap seconds exist in UTC but most systems ignore them.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
pewuw [repair] timestamp #1: the IANA time zone database changes several times a year
pewuw [repair] timestamp #2: adding a month to January 31 has no single right answer
pewuw [note] timestamp #3: time zone abbreviations like CST are ambiguous across region
pewuw [repair] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
pewuw [pass] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
pewuw [pass] timestamp #6: leap seconds exist in UTC but most systems ignore them
pewuw [note] timestamp #7: the IANA time zone database changes several times a year
pewuw [note] timestamp #8: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
