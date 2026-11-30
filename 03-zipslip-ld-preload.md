# ZipSlip + `ld.so.preload` → root in a container

**Class:** path traversal in archive extract  
**Stack:** Linux container (Cloud Run / similar), ZIP import  
**Auth required:** whatever the upload endpoint requires (sometimes none)  
**Impact:** RCE as uid=0 when the container runs as root

## Summary

The import path unzipped attacker-controlled entries without checking `..`. That is a file write anywhere the process can write. Writing `/etc/ld.so.preload` plus a shared object in `/tmp` runs attacker code on the next ELF exec. A root container makes that uid=0.

## Chain

1. Upload a ZIP whose entries are `../../etc/ld.so.preload` and `../../tmp/evil.so`.
2. Extract writes both files.
3. Next process load of the dynamic linker dlopens `evil.so`.
4. Constructor runs `system(...)`.
5. Confirm via a file oracle if egress is blocked.

```c
__attribute__((constructor)) void init(void) {
    system("id > /tmp/id.out");
}
```

## Root cause

- Entry names are joined onto the dest dir with no `realpath` stay-in-dir check.
- Image has no `USER`; the app is pid 1 as root.
- `/etc` is writable.

VPC egress may block a reverse shell. A write/read oracle is enough to prove RCE.

## Fix

- Reject ZIP names containing `..`; after join, `realpath` must stay under the dest dir.
- `USER 1000` (or distroless non-root). Read-only root filesystem where possible.
- `chattr +i /etc/ld.so.preload` if unused; alert on writes to it.
- Do not treat “internal” upload APIs as trusted.
