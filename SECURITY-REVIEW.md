# Security Review: TanStack Start XSS

## Finding

- **Severity:** High
- **Advisory:** [GHSA-qx66-fv34-fjm8](https://github.com/TanStack/router/security/advisories/GHSA-qx66-fv34-fjm8)
- **CVE:** CVE-2026-102989
- **Confidence:** 10/10
- **Status:** Fixed

The dependency locks resolved TanStack Start versions below the patched minimums. The affected package versions were:

| Lockfile | `@tanstack/react-start` | `@tanstack/start-server-core` |
|---|---:|---:|
| `package-lock.json` | 1.168.27 | 1.169.16 |
| `bun.lock` | 1.168.26 | 1.169.15 |

These versions fell below the advisory's patched minimums of `@tanstack/react-start` 1.168.60 and `@tanstack/start-server-core` 1.169.39.

## Remediation

- Raised the declared `@tanstack/react-start` minimum to `^1.168.60`.
- Regenerated both lockfiles. The npm lock now resolves `@tanstack/react-start` 1.170.1 and `@tanstack/start-server-core` 1.169.46; the Bun lock resolves 1.170.0 and 1.169.45, respectively.

## Validation

- `npm ci --no-audit --no-fund` completed successfully.
- `npm ls @tanstack/react-start @tanstack/start-server-core --depth=3` confirmed the installed packages are above the patched minimums.
- `npm run build` completed successfully.

Dependency deprecation notices remain for `tsconfck`, `node-domexception`, and Recharts 2; they were not part of this advisory and were not changed.
