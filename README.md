# viquv

viquv validates calendar files for priority summary and reports problems in a stable, sortable format.

Priority summary checks for calendar files (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about priority summary
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/viquv/releases) and [wiki](https://github.com/tahuq/viquv/wiki)

## The problem

Exceptions to a recurrence are stored as separate RECURRENCE-ID events. That alone justifies a check. Add the fact that UID collisions make clients merge unrelated events.

## Quick start

```sh
npx viquv sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Recurrence rules with time zones expand differently across DST changes.
- All-day events use DATE values, not midnight date-times.
- VTIMEZONE blocks can disagree with the current IANA rules.
- Lines longer than 75 octets must be folded.

## Setup

```sh
npm install github:tahuq/viquv
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N events |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest event that shows the problem.

## Reference

Exceptions to a recurrence are stored as separate RECURRENCE-ID events. UID collisions make clients merge unrelated events. Recurrence rules with time zones expand differently across DST changes. All-day events use DATE values, not midnight date-times. VTIMEZONE blocks can disagree with the current IANA rules. Lines longer than 75 octets must be folded.

## Example run

```
[FIXABLE] viquv event=1 exceptions to a recurrence are stored as separate RECURRENCE
[FIXABLE] viquv event=2 UID collisions make clients merge unrelated events
[OK] viquv event=3 recurrence rules with time zones expand differently across D
[OK] viquv event=4 all-day events use DATE values, not midnight date-times
[WARN] viquv event=5 VTIMEZONE blocks can disagree with the current IANA rules
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

viquv only handles priority summary for calendar files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
