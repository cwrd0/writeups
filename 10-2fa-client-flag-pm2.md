# Client-supplied 2FA flag → upload traversal → PM2 as root

**Class:** auth logic · local privilege  
**Stack:** PHP app, PostgreSQL, PM2  
**Auth required:** password only (OTP skipped)  
**Impact:** authenticated SQLi then root on the box if PM2 runs attacker-writable files as root

## Summary

The second login step took a body flag that meant “OTP already checked.” Sending `0` created a full session. Inside the app, a preview parameter went into SQL as the `postgres` superuser (`pg_read_file` = LFI). Upload joined a client path; `../` + `.php` wrote a webshell. `www-data` could also overwrite a file PM2 ran as root.

## Chain

1. Login with user/password. On the OTP step, send the server's own “verified” flag from the client.
2. Find a numeric filter concatenated into SQL. Error-based extract is enough; `pg_read_file` as superuser is LFI of the host.
3. Upload: extension check was client-side. A second parameter was joined into the dest path — `../` + `.php` dropped the file in an executable directory.
4. `www-data` could overwrite a `.js` file in PM2's ecosystem. PM2 ran as root with `--watch` on that directory — any file change triggered an automatic restart and re-execution as root.

```
POST /login
...otp_verified=0   # example name; the bug is “client sets server state”
→ session cookie, 2FA skipped
```

## Root cause

Auth state in the request body. App DB user is the superuser. Upload path is concatenated. A process manager as root watching files owned by the web user.

## Fix

- 2FA success lives only in the server session, set after a checked OTP. Drop the client flag.
- Parameterized queries. App role with table-level rights, never `postgres`.
- PM2 (or systemd) under a dedicated user; files it executes `root:root` `0644` or tighter, not writable by `www-data`.
- Server-side extension allowlist; uploads outside the docroot.
