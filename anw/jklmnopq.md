# jibot

jibot exists because lame grade on DNS records kept going wrong in our scripts.

jibot - lame grade for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Getting it

```sh
npm install github:fehoz/zo
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx jibot sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: trailing dots make a name absolute; without one it may be completed with a search domain. Also, a CNAME cannot coexist with other records at the same name.

## What it catches

- Wildcard records do not match names that exist with other types.
- SPF allows at most 10 DNS lookups during evaluation.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- TXT records longer than 255 bytes are split into several strings.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
jibot [repair] record #1: trailing dots make a name absolute; without one it may be co
jibot [pass] record #2: a CNAME cannot coexist with other records at the same name
jibot [pass] record #3: wildcard records do not match names that exist with other ty
jibot [pass] record #4: SPF allows at most 10 DNS lookups during evaluation
jibot [repair] record #5: TTLs are cached by resolvers, so lowering one takes effect o
jibot [repair] record #6: TXT records longer than 255 bytes are split into several str
jibot [pass] record #7: trailing dots make a name absolute; without one it may be co
jibot [pass] record #8: a CNAME cannot coexist with other records at the same name
jibot [note] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
