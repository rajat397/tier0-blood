# tier0-blood

Keyless free-search CLI written in **Blood** (v0.0.28): queries Hacker News
(Algolia), Wikipedia, and OpenAlex over HTTPS and prints one line per hit:

```
[hn] Title — https://news.ycombinator.com/item?id=<id> (<points> pts)
[wiki] Title — https://en.wikipedia.org/wiki/<Title> :: <snippet ≤160 chars, tags stripped>
[openalex] Name — <doi-or-id>
```

Exit codes: `0` ≥1 hit · `1` no hits / all sources unavailable (per-source
`[src] unavailable: …` lines on stdout) · `2` usage.

No API keys, no logins, no cookies. Part of the `tier0-search` kit
(`--backend blood`); the Python `--backend free` is the fallback.

Sibling project: [No-Expire QR](https://rajat397.github.io/qr-noexpire/) — static QR generator + expiry checker, 100% in-browser.

## Build

Requires Blood 0.0.28 (`blood-0.0.28-linux-x86_64.tar.gz` from
`anomalyco/blood` releases) and **Clang ≥ 16** for native builds
(`BLOOD_CC=/path/to/clang`, or install clang-17/18):

```sh
blood pkg lock
blood check
blood test --engine vm          # pure parser/unit tests, no Clang needed
BLOOD_CC=/path/to/clang-18 blood build tier0blood.main -o tier0-blood
./tier0-blood "screen recorder free chrome" 3
```

Dependencies (first-party Blood packages, pinned by `package.lock`):
`http` + `http.tls` (+ transitive `tls`, `tls.io`, `schedule`).
Note: `http.tls` is marked **unaudited** by upstream. This tool keeps
certificate validation on (system roots) and fails closed per source;
treat it as a single-user research tool, not a production TLS boundary.

## Layout

- `lib.blood` — URL builders (pure), JSON parsers (pure, VM-tested),
  transport (`http.Client`), `main() -> u8` in
  `tier0blood.main` (exit code is the return value).
- `package.blood` / `package.lock` — manifest with capability grants.
