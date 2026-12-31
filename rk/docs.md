# sakaq

I wrote sakaq after the third time loc tally in DNS records broke a release; it is one TypeScript file.

sakaq - loc tally for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/zo/releases) and [wiki](https://github.com/fehoz/zo/wiki)

## Motivation

Background. TXT records longer than 255 bytes are split into several strings. On top of that, wildcard records do not match names that exist with other types.

## Running it

```sh
npx sakaq sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- A CNAME cannot coexist with other records at the same name.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:fehoz/zo
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
sakaq [note] record #1: TXT records longer than 255 bytes are split into several str
sakaq [pass] record #2: wildcard records do not match names that exist with other ty
sakaq [note] record #3: trailing dots make a name absolute; without one it may be co
sakaq [note] record #4: a CNAME cannot coexist with other records at the same name
sakaq [repair] record #5: TTLs are cached by resolvers, so lowering one takes effect o
sakaq [repair] record #6: SPF allows at most 10 DNS lookups during evaluation
sakaq [pass] record #7: TXT records longer than 255 bytes are split into several str
sakaq [repair] record #8: wildcard records do not match names that exist with other ty
sakaq [note] record #9: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

sakaq only handles loc tally for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
