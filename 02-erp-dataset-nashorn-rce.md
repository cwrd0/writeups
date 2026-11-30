# TOTVS Fluig dataset SOAP → Nashorn → RCE

**Class:** unsandboxed server-side script  
**Stack:** TOTVS Fluig, SOAP `ECMDatasetService`, Nashorn (JVM)  
**Auth required:** service account (often sitting in the public frontend)  
**Impact:** RCE as the Fluig service user

## Summary

Fluig datasets are Nashorn scripts with a full Java runtime. `updateDataset` / `addDataset` accept an `impl` field and run it. There is no script sandbox. If the SOAP password is recoverable from a public bundle or from another dataset, this is code execution.

## Chain

1. Public JS bundle holds an OAuth or SOAP client used by the frontend.
2. List editable datasets; some `impl` bodies contain integration passwords.
3. `updateDataset` with `impl` calling `java.lang.Runtime.getRuntime().exec(...)`.
4. Trigger via `getDatasetValues` / `POST /api/public/ecm/dataset/datasets`.
5. stdout comes back as a dataset column.

## Root cause

Nashorn is not a query DSL. It is `eval` with `Runtime.exec`. The API is documented as “configuration” and treated that way in reviews.

```javascript
function createDataset(fields, constraints, sortFields) {
  var ds = DatasetBuilder.newDataset();
  ds.addColumn("OUT");
  var p = java.lang.Runtime.getRuntime().exec(["cmd.exe", "/c", "whoami"]);
  var sc = new java.util.Scanner(p.getInputStream()).useDelimiter("\\A");
  ds.addRow([sc.hasNext() ? sc.next() : ""]);
  return ds;
}
```

## Fix

- Treat dataset write as a code-exec API: MFA, admin-only, IP allowlist, audit diff of `impl`.
- Stop putting SOAP/OAuth secrets in public bundles or in dataset source.
- Run Fluig as a dedicated account with no domain-admin and no extra shares.
- Prefer sandboxed query-only datasets if the business logic does not need JVM.
