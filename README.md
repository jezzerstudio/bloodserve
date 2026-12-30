# bloodserve

A tiny static file server written in [Blood](https://blood-lang.org/), the
pre-alpha systems language from Anomaly (the OpenCode team), in the spirit
of `python3 -m http.server`. Built on 2026-12-30 against **Blood 0.0.28**.
Blood is early pre-alpha with no backward compatibility, so expect this code
to need changes as the language moves.

## Usage

```
bloodserve [OPTIONS] [DIR]
  -p, --port PORT   port to listen on (default 8000)
      --host ADDR   IPv4 address to bind (default 0.0.0.0)
  --help / --version
```

```sh
bloodserve                 # serve . on http://0.0.0.0:8000/
bloodserve -p 3000 site/   # serve site/ on port 3000
```

Serves `index.html` for directories that have one, a simple HTML listing
for directories that do not, common MIME types (html/css/js/json/png/jpg/
svg/pdf/zip/mp4/wasm/...), `404` for missing paths, `403` for paths that
try to escape the served root (`/../`), and logs every request as
`METHOD PATH STATUS BYTES` on stderr. GET and HEAD only.

HTTP/1.1 is implemented directly over `std.sys.Net` — no `pkg/http`
dependency — which keeps the binary at 437 KB and the whole server in one
readable file.

## Limits, honestly

- **Not for production.** No TLS, no authentication, no keep-alive
  (`Connection: close` always), no range requests, no caching headers,
  no compression.
- One connection at a time: a slow client blocks everyone else.
- IPv4 only, request headers capped at 64 KiB, files read whole into
  memory.
- Directory listing links are not URL-encoded, so names with spaces or
  `#` will not round-trip.

## Build

```sh
blood check
blood test
blood build -o ./bloodserve   # 437 KB on Linux x86-64
```

## License

MIT
