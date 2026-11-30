# JWT secret in a public image layer

**Class:** secret in image history  
**Stack:** Docker Hub (or any public registry), HS256 JWT  
**Auth required:** `docker pull` as anonymous  
**Impact:** forge service JWTs; call any API that trusts that secret

## Summary

A public image had a `.env` copied in a layer. `JWT_SECRET` was in that file. HS256 meant the secret *is* the signing key. Any claim set — role, tenant, admin — could be signed locally and sent to APIs that only check the signature.

## Chain

1. Find an org image tagged `latest` / `dev` / `homolog` on a public registry.
2. `docker history` / `docker save | tar` / secret scanners on layers — `.env`, `application.yml`, baked `ENV`.
3. Sign a JWT with the leaked HS256 secret and an admin-shaped payload.
4. Call an internal-looking HTTP API that is actually reachable from the internet and only checks `Authorization: Bearer`.

```python
import jwt
token = jwt.encode({"sub": "admin", "role": "superuser"}, SECRET, algorithm="HS256")
```

## Root cause

Secrets in layers survive even after a later `rm`. `docker history` still has them. A JWT secret used as a shared HS256 key across tenants turns one leaked string into a platform-wide auth bypass.

The finding is the layer leak plus “this API believed the signature.” Tenant inventory is not required to prove it.

## Fix

- Rebuild without secrets in `COPY` / `ENV`. Rotate the JWT secret (this invalidates every minted token).
- Inject secrets at runtime (Vault, cloud secret manager). Scan images in CI (`trivy`, `trufflehog`).
- Prefer RS256/ES256 with the private key off the image.
- Admin RPCs need mTLS or a second factor, not only a service JWT.
