# SSRF `gopher://` → Redis → cron as root

**Class:** SSRF · unauthenticated Redis  
**Stack:** URL-fetch API, Redis RESP, Kubernetes  
**Auth required:** none  
**Impact:** RCE as root inside the pod if Redis can write cron

## Summary

A fetch parameter accepted arbitrary URLs. `gopher://127.0.0.1:6379/` speaks raw RESP. Redis had no `requirepass` and ran as root. `CONFIG SET dir /etc/cron.d` + `BGSAVE` drops a cron line. NetworkPolicy can still block egress; it does not block the write.

## Chain

1. OOB HTTP confirms the server fetches attacker URLs.
2. `gopher://127.0.0.1:6379/` with a `PING` / `INFO` RESP body — Redis, no AUTH.
3. `CONFIG SET dir /etc/cron.d` and `CONFIG SET dbfilename` to a cron filename.
4. `SET` a value that contains a valid cron line, then `BGSAVE`.
5. Cron runs the line as root. Prove with a local file oracle, not a reverse shell.

RESP wire format (lab only). Each command is `*<argc>\r\n$<len>\r\n<arg>\r\n`:

```
*4\r\n$6\r\nCONFIG\r\n$3\r\nSET\r\n$3\r\ndir\r\n$11\r\n/etc/cron.d\r\n
*4\r\n$6\r\nCONFIG\r\n$3\r\nSET\r\n$10\r\ndbfilename\r\n$3\r\njob\r\n
*3\r\n$3\r\nSET\r\n$1\r\nx\r\n$36\r\n\n* * * * * root id > /tmp/id.out\n\r\n
*1\r\n$6\r\nBGSAVE\r\n
```

BGSAVE writes the full RDB — binary header, encoding bytes, the key/value, checksum. The cron parser reads `/etc/cron.d/job` line by line and skips anything it cannot parse. The `\n` before the cron line isolates it from the binary garbage. Without the leading newline the line runs into RDB bytes and fails to parse.

`gopher://` sends everything after the third slash as raw bytes to the TCP socket. Percent-encode `\r` as `%0d` and `\n` as `%0a`. URL length after encoding is large; split commands across separate SSRF requests.

## Root cause

Three misses, any one of which breaks the chain: no SSRF allowlist, Redis without a password bound to TCP, Redis as root with a writable `/etc/cron.d`.

A default-deny egress NetworkPolicy is useful containment. It is not a substitute for Redis auth.

## Fix

- Allowlist fetch URLs. Block loopback and RFC1918 at the client. Disable `gopher://` and `file://`.
- `requirepass` (or ACL). Prefer a Unix socket over TCP. Non-root Redis user.
- Read-only container filesystem; `/etc/cron.d` not writable by the app.
- Keep egress NetworkPolicy.
