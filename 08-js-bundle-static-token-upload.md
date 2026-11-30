# Static token in a public JS bundle → JSP upload

**Class:** hardcoded credential · unrestricted upload  
**Stack:** Webrun / Maker, Apache Tomcat, public JS  
**Auth required:** none (token is in the bundle)  
**Impact:** RCE as the Tomcat service account

## Summary

The public bundle sent a fixed `Authorization` value on every `.rule` call. An image-upload action trusted `extension` from the client and wrote the file under the Tomcat docroot. `extension=jsp` plus a JSP body is code execution. The same token may ship in that product version, not only in one customer build.

## Chain

1. Download the public JS. Search for `Authorization`, `Bearer`, `token`.
2. Replay an upload action with that header.
3. Set `extension` to `jsp` (or `jspx`) and send a base64 body.
4. Response includes a URL under the web root; GET it.

```json
{
  "fileName": "img.jsp",
  "extension": "jsp",
  "fileType": "image/jpeg",
  "imageBase64": "<base64 of a lab JSP>"
}
```

Three independent bugs: static token, no server-side type check, upload dir executable. Fix any one. Tomcat as `LOCAL SERVICE` often has `SeImpersonatePrivilege`; that is a Windows default, not a fourth vuln.

## Root cause

A product-wide Bearer token in frontend code is a password in git. Client-declared MIME is not a security control. Tomcat will run JSP from any dir in the context.

## Fix

- Per-session tokens issued after login. Rotate anything that was in a bundle.
- Magic-byte allowlist on upload; deny `.jsp` / `.jspx` / `.war`. Store files outside the context with execution off.
- Tomcat service account without `SeImpersonatePrivilege`.
