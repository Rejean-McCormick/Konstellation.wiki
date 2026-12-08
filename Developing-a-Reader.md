# Developing or Extending a Kristal Reader

## Private reader routes and qualification

> Source: `docs/34-v11-local-reader.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Routes (read scope plus local allowlist required)

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/v11/catalog` | Dataset IDs, titles and allowed locale names; omits private paths |
| GET | `/api/v11/view?dataset=framework-demo&locale=fr-CA` | Validated, derived v11 dataset view; includes source SHA references and lexical coverage |
| GET | `/api/v11/neighborhood?dataset=framework-demo&locale=fr-CA&id=KQ1001` | An entity's neighborhood with KQ/KP/KA/KS references |

Routes return `404` when the reader is not configured or a dataset/locale/entity is unavailable; a principal outside the explicit local allowlist receives `403`. Bad Python validation responses do not reveal private subprocess details. Source files are revalidated/read on requests and remain unchanged. These APIs are **not equivalent to the v6/v10 Reader Policy APIs**.

### Verification and limits

```bash
node --test tests/kristal-v11-reader.test.mjs
python tools/validate.py
node scripts/check-svelte-structure.mjs
node scripts/check-frontend-security.mjs
node scripts/check-docs.mjs
```

The test `tests/kristal-v11-reader.test.mjs` has an optional real-external-repos case. Set `KRISTAL_FRAMEWORK_ROOT` and `KRISTAL_INTEGRATION_PACK_ROOT` to **matching pinned checkouts**, optionally `KRISTAL_PYTHON`, to enable it. Without them, that test is explicitly **skipped**, not passed.

The dated v11 local validation report (`docs/VALIDATION_V11_LOCAL_PREVIEW_2026-10-27.md`) records successful targeted checks with external checkouts, but the original environment had Node 22.16.0 and lacked the release lockfile, installed npm dependencies, a full Astro/Playwright build and production authorization/scale tests. The source archive alone cannot revalidate the external pin set. Final `1.0.0` qualification has **not** been established.

## When is a new reader needed?

If a workspace contains a v9 state but no known semantic representation, Konstellation can expose its technical topology. A **specialized reader** is useful when a specific logical type needs lossless interpretation (multiplex graphs, epistemic corpora, procedures, ASTs, and so on). Avoid a branch such as `if (corpus === "Catho")` for capabilities that should be generic.

## Recommended approach

1. Study the **Framework contracts** and a real example of that artifact type.
2. Define a **versioned, noncanonical reader contract**, with bounds, identities, provenance, and uncertainty states.
3. Validate paths, bytes, file sizes, hashes, and resource limits at read time.
4. Adapt data to the Konstellation pack format and validate against `contracts/` **without weakening schemas**.
5. Expose readable domain kinds plus advisory `preferredKind` and `featuredKinds`; retain access to technical views.
6. Preserve relationships and statuses without turning candidate claims into established facts. For human-readable UI output, prefer **explicitly registered localized labels**; preserve raw identifiers and show an honest unresolved label when none is available.
7. Add fixtures, access-control tests, regression tests, Kristal-switching tests, and frontend checks.
8. Document what was **actually tested** and what is not yet qualified.

## Real-world case: `domain <= 10`

Catho's graph had 13 node families. Schema `relation-registry/0.2` allows a maximum of **10 domain types per relation definition**. The chosen fix **partitions the definitions** rather than deleting assertions or silently broadening the standard. See `docs/36-correctif-registre-relations-catho.md`.

## Important files

- `server/integrations/kristal-local-v10.mjs`
- `server/integrations/local-catalog.mjs`
- `server/integrations/kristal.mjs`
- `src/lib/semantic-display.mjs`
- `tests/semantic-display.test.mjs`
- `server/pack.mjs`
- `contracts/relation-registry.schema.json`
- `tests/neutral-local-catalog.test.mjs` and local reader tests
- `docs/23-extension-guide.md`, `docs/27-behavior-by-kristal.md`

## Do not exceed the reader's mandate

A reader does not issue C1 qualification, make C2 decisions, invent State Commitments, or publish anything. A projection is **always derived** and must preserve epistemic status conservatively. Replacing `P138` by a French display label is **not** a conversion of the underlying Wikidata statement or evidence. Do not synthesize natural-language truth statements from unknown predicates.
