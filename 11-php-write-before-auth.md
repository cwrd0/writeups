# File write before the auth check + path traversal

**Class:** logic bug · path traversal  
**Stack:** PHP, mobile sync upload  
**Auth required:** none (the write runs first)  
**Impact:** arbitrary file write, then RCE if the dest is in the docroot

## Summary

The upload action called `fopen` / `file_put_contents` using a client filename, then checked the password. The JSON error said “unauthorized”; the file was already on disk. `filename=../../../cache.php` put PHP in the web root.

## Chain

1. Directory listing on a log path may leak password hashes — useful, not required.
2. POST the upload with any id/password. Observe 401/error **and** a new file.
3. `filename` with `../` escapes the temp dir.
4. `body` is the file contents.

```php
// what the handler effectively did
file_put_contents($tmp . "/" . $filename, $body); // first
if (!check_auth($id, $password)) { json_error("invalid"); exit; }
```

Guard after a side effect is not a guard.

## Fix

- Auth and path check, then write. Early return on failure with no I/O.
- `basename($filename)` plus `realpath` must stay under the dest directory.
- Disable indexes on log dirs. Do not write password hashes into web-readable logs.
- Temp files outside the docroot; `php_admin_flag engine off` on that directory.
