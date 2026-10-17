# Testing, Validation, and Qualification

## Available repository checks

With a compatible Node.js installation and installed dependencies:

```powershell
npm test
npm run test:ui
npm run build
npm run test:e2e:smoke
npm run test:e2e
npm run check:svelte-structure
npm run check:frontend-security
npm run release:preflight
npm run release:check
```

E2E commands require the appropriate Playwright browser installations and dependencies. The full pipeline is a **qualification condition**; the existence of scripts in `package.json` does not prove they passed on a user's computer.

## Essential neutral-selector regressions

- Starting without an active Kristal does not automatically open Théophile or Catho.
- The catalog lists only authorized immediate subdirectories.
- An incompatible entry appears unavailable and cannot be opened.
- Malicious names, symbolic links, and paths outside the root are rejected.
- Switching Kristals resets queries and rebuilds an authorized context.
- A Manager export never expands read permissions.
- `stale` Discovery is not presented as canon validation.
- Relationships remain schema-compliant with more than 10 source types.
- The interface remains usable on the supported Node/Windows version.

## Validation inherited from previous patches

Targeted unit tests were run while preparing earlier archives, including the local selector, Catho reader, and relationship partitioning. Snapshot documentation records these results, **but no complete Windows/Playwright build was reproduced for this documentation edition**. The wiki therefore makes no claim of release 1.0 certification or cross-repository conformance.

## Releasing 1.0

Do not tag `1.0.0` until the reproducible lockfile, contracts, tests, build evidence, E2E, benchmarks, security checks, and release manifest satisfy the documented gates. See `docs/25-release-1.0.md`, `docs/VALIDATION-v1.0-RC.md`, and `docs/IMPLEMENTATION.md`.
