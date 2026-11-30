# Hosting-agent JWT in a public WordPress route → MCP → RCE

**Class:** authentication bypass  
**Stack:** WordPress, Newfold/Bluehost `nfd-agents`, MCP  
**Auth required:** none  
**Impact:** RCE as the site user

## Summary

A public REST route from the hoster's AI helper plugin returned a signed admin JWT for the hosting control plane. That JWT opened an MCP session that proxies WordPress admin APIs. Installing a plugin that runs PHP was enough for code execution. No site credentials.

## Chain

1. `GET /wp-json/nfd-agents/chat/v1/config` — unauthenticated — returns `jarvis_jwt` with `role: admin`.
2. `POST /wp-json/blu/mcp` with `Authorization: Bearer <jwt>` — MCP session.
3. MCP tool `blu-run-api-function` calls `POST /wp/v2/plugins` and activates a snippet plugin.
4. Create an active snippet that runs on `init`.
5. Hit the front page; the snippet runs as the PHP user.

## Root cause

The config route has no `permission_callback`. It treats the browser chat widget as trusted and hands it a hosting-admin token. MCP then trusts that token as site admin.

```
GET /wp-json/nfd-agents/chat/v1/config?consumer=help_center
→ 200  {"jarvis_jwt":"eyJ...", "gateway_url":"..."}
```

Lab check: decode the JWT, confirm `role` / `act.role` is admin, confirm the route is reachable with no cookie.

## Fix

- Deny anonymous access on the config route (`permission_callback` → false unless `is_user_logged_in()`).
- Rotate the leaked JWT and the hoster-side signing key.
- MCP must require a WordPress nonce / session, not only the hoster JWT.
- Restrict `POST /wp/v2/plugins` to administrators.
- Alert on plugin installs and on new executable snippets.
