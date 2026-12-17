# limor

Need spring summary for cron schedules without pulling in a framework? limor does that one job in plain TypeScript.

limor: compact cron utility for spring summary (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about spring summary
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/limor/releases) and [wiki](https://github.com/fehoz/limor/wiki)

## Install

```sh
npm install github:fehoz/limor
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx limor input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N expressions |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Two details cause most bugs here. First, some implementations accept seconds as a sixth field and others reject it. Second, quiet hours spanning midnight need wrap-around logic.

## Edge cases it handles

- Time zones must be explicit or the host clock decides.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- @reboot and other macros are not portable across schedulers.
- Daylight-saving transitions can skip or repeat a scheduled hour.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Some implementations accept seconds as a sixth field and others reject it. Quiet hours spanning midnight need wrap-around logic. Time zones must be explicit or the host clock decides. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. @reboot and other macros are not portable across schedulers. Daylight-saving transitions can skip or repeat a scheduled hour.

## Example report

```
limor: expression 1: ok - some implementations accept seconds as a sixth field and oth
limor: expression 2: warn - quiet hours spanning midnight need wrap-around logic
limor: expression 3: warn - time zones must be explicit or the host clock decides
limor: expression 4: ok - day-of-month and day-of-week are OR-ed in classic cron, not 
limor: expression 5: warn - @reboot and other macros are not portable across schedulers
limor: expression 6: warn - daylight-saving transitions can skip or repeat a scheduled h
limor: expression 7: fix - some implementations accept seconds as a sixth field and oth
limor: expression 8: ok - quiet hours spanning midnight need wrap-around logic
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
