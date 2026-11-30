# Writeups

Authorized pentest notes. Each item is a **technique**, not a client.

No company names, domains, IPs, credentials, or production PoCs. Payload samples are generic and meant for a lab you control.

---

I hunt chained web/API bugs: leaked secrets, SSRF into internal trust, ERP scripting engines, and auth that the client gets to set.

| # | Writeup | Class |
|---|---------|-------|
| 01 | [Hosting-agent JWT in a public WordPress route → MCP → RCE](01-hosting-agent-jwt-mcp-rce.md) | Auth bypass · WordPress |
| 02 | [TOTVS Fluig dataset SOAP → Nashorn → RCE](02-erp-dataset-nashorn-rce.md) | ERP · JVM |
| 03 | [ZipSlip + `ld.so.preload` → root in a container](03-zipslip-ld-preload.md) | Upload · Linux |
| 04 | [SSRF → Jolokia `Runtime.exec` → webroot oracle → Vault `-dev`](04-ssrf-jolokia-vault.md) | SSRF · secrets |
| 05 | [SSRF `gopher://` → Redis → cron as root](05-ssrf-gopher-redis-cron.md) | SSRF · Redis |
| 06 | [JWT secret in a public image layer](06-jwt-secret-container-image.md) | Secrets · supply chain |
| 07 | [Casdoor: SQLi → `general_log` → webhook SSRF → LFI](07-iam-sqli-mysql-generallog.md) | SQLi · SSRF · Windows |
| 08 | [Static token in a public JS bundle → JSP upload](08-js-bundle-static-token-upload.md) | Hardcoded creds |
| 09 | [Rails `render inline:` SSTI](09-rails-ssti-render-inline.md) | SSTI |
| 10 | [Client-supplied 2FA flag → upload traversal → PM2 as root](10-2fa-client-flag-pm2.md) | Auth · privesc |
| 11 | [File write before the auth check + path traversal](11-php-write-before-auth.md) | Logic · PHP |

---

Engagements were written-authorized. Access used for impact proof was dropped at the end of the session. If a product is named, it is the software class, not the customer who ran it.
