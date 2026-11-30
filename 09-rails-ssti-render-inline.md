# Rails `render inline:` SSTI

**Class:** server-side template injection  
**Stack:** Ruby on Rails, ERB  
**Auth required:** none on the affected action (or a low session)  
**Impact:** RCE as the app user; session forgery if `secret_key_base` is readable

## Summary

An action passed a query parameter to `render inline:`. ERB evaluates `<%= %>`. Backticks are shell. Dev-mode in production (`/rails/info/properties`, `/rails/info/routes`) makes the sink easy to find; it is not required for the bug.

## Chain

1. If `/rails/info/*` is open, use it to list routes and the app root. If not, fuzz actions that take `query` / `template` / `inline`.
2. `<%= 7*7 %>` reflects `49`.
3. `<%= \`id\` %>` — command exec.
4. Read `config/credentials` / env only as far as needed to show impact. Rotate `secret_key_base` rather than pasting it into a writeup.

```
GET /<action>?query=<%= 7*7 %>
→ 49
```

`render inline:` with user input is `eval`. Code review should grep it the same way as `eval` and `system`.

## Fix

- Never pass request params to `render inline:` / `render inline: params[...]`.
- `config.consider_all_requests_local = false`, environment `production`, disable `/rails/info/*`.
- `secret_key_base` from the environment or a secret manager; rotate on exposure.
- `config.action_mailer.default_url_options` must hardcode the canonical host.
