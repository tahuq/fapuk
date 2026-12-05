# Using fapuk

This usage guide shows how to run fapuk on calendar files, from a one-off uid guard check to a step in a CI job.

```sh
npx fapuk sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N events |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
