# C1 Private V11 Explorer

**December 7, 2026 snapshot review.** December 7: 1.0.0-rc.2 now supports private native v11 exploration in the historical main UI, paged MESH and declared cross-Kristal references. No final/public qualification.

## Reader selection
The historical `/` is the main explorer; `/v11` is a diagnostic of the optional reader, not a second application. Use a verified existing private configuration, Node >=24.15, Python >=3.11/jsonschema and genuine lockfile. Enable the local C1 profile only on loopback, with anonymous/public read disabled. Each allowed principal must be authorized for all configured datasets; fine-grained assertion authorization is not attested.

## Native C1 API
Discover `/api/kristals`, then `/api/bootstrap` with `X-Konstellation-Kristal: <dataset>:<locale>`. Use native IDs and context. `POST /api/c1/reference-targets` finds explicitly declared exact external references, candidate or accepted, not equality of local IDs. Bootstrap the destination, check `/api/c1/reference` against dataset, namespace, graph, local ID, external ID, mapping and relation, then request `/api/constellation`. Both `identity_equivalence=false` and `publication_authorized=false` remain mandatory. Refresh bootstrap for stale context (409); never bypass 403.

## MESH and language
Search `/api/c1/mesh/search`, page neighbors through `/api/constellation`; the full view is refused (`V11_PAGED_REQUIRED`). Preserve native references and declared lexical fallback, including truncated labels; never fabricate a missing name. The historical selector offers 14 choices, the private profile six (fr,en,es,it,fi,de).

## Evidence
The December 7 guide reports actual private reading and cross-Kristal round-trip, 37 targeted tests, successful Astro build and four language-contract tests. MESH global filters/Koreograph, final visual checks, full suite and public qualification remain open. Configuration, sidecars and private results are excluded from this wiki.

## Repository evidence

- `docs/ai/USAGE_C1.md`
- `docs/FINAL_SYSTEM_BRANCH03.md`
- `server/index.mjs`
- `tests/c1-mesh-explorer-engine.test.mjs`

Reported results come from these sources; application test campaigns were not rerun for this wiki update.

## December 8 — UI locale and KU3 incoming navigation

The main Explorer now chooses a supported UI locale in this order: explicit `ui` URL parameter, saved preference, browser language list, browser language, then English. Tags are normalized and may fall back to a supported base language. The C1 profile uses its own allowed locales. Initial selection is not persisted as an explicit user choice; deliberate selection updates the saved preference and existing `ui` URL parameter (and `ku3_locale` for private C1).

A KU3 incoming target is accepted for navigation only in the private C1 profile on loopback, with an available dataset, a syntactically valid KQ, a 64-hex graph digest and a supported `ku3_locale`. An explicit supported `ui` overrides that display preference. The authenticated reader still validates the target; UI preferences do not admit a lexical layer, establish identity or bypass authorization. No browser or cross-reader runtime test was executed for this V11.1 update.

Source: `src/components/Explorer.svelte`.
