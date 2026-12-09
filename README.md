> **Moved.** This guard is now `moat` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# moat

**An SSRF guard that proves — in CI — it blocks every inward target and allows public ones.**

Server-Side Request Forgery turns a feature that fetches a URL into a way to
reach *inward*: the cloud metadata endpoint, a loopback admin port, a neighbour
on the private network. `moat` decides whether a URL is safe to fetch **before**
any request leaves the process, and proves the decision both ways on every push.

```
http://169.254.169.254/  (cloud metadata) ─► BLOCK
http://localhost, 127.0.0.1, [::1]         ─► BLOCK
10/8, 172.16/12, 192.168/16, 169.254/16    ─► BLOCK
file://, gopher://                         ─► BLOCK (scheme)
https://93.184.216.34, 8.8.8.8, public v6  ─► ALLOW
```

## How it decides

[`moat.py`](moat.py), in `is_allowed(url)`:

1. **Scheme allowlist** — only `http`/`https`; `file://`, `gopher://`, etc. are
   refused (those are classic SSRF pivot schemes).
2. **Resolve, then classify** — the host is resolved and **every** returned
   address must be globally routable. If any address is loopback, private,
   link-local, reserved, multicast or unspecified, the URL is refused. Checking
   *all* answers blocks DNS-rebinding that mixes one public and one private
   record, and the link-local rule covers `169.254.169.254` by construction.

## Run it

```bash
bash tests/run_ssrf.sh
```

Expected tail:

```
 moat SSRF guard: 14 passed, 0 failed
```

## Layout

```
moat.py              the guard: scheme allowlist + resolve-and-classify
tests/test_moat.py   the two-way proof (11 inward targets blocked, 3 public allowed)
tests/run_ssrf.sh    runs it in a pinned Python image
.github/workflows/   CI: the SSRF proof + shellcheck
```

## Limits (what this does and does not prove)

- **It is a pre-flight guard, not a fetching client.** A complete defence must
  re-run `is_allowed` on **every redirect hop** (a public URL can 302 to
  `169.254.169.254`) and resolve + connect to the *same* address it validated
  (to defeat TOCTOU/rebinding between the check and the socket). moat gives the
  decision; wire it into a fetcher that pins the validated IP.
- **Allowlisting beats denylisting for high-value egress.** Blocking private
  space stops the common case; environments with stricter needs should pin an
  *allowlist* of destinations (see the companion `sluice` DNS-egress repo).
- **Public tests use IP literals on purpose.** Asserting against live public
  DNS would be flaky; the classifier is exercised with literal addresses so the
  proof is deterministic. Hostname resolution is covered via `localhost`.
- **It does not inspect response content** or enforce size/timeouts — those are
  the fetcher's job.

## License

MIT — see [LICENSE](LICENSE).
