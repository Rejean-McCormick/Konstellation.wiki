# Local API and Public Contracts

> **December 7, 2026 update:** December 7: 1.0.0-rc.2 now supports private native v11 exploration in the historical main UI, paged MESH and declared cross-Kristal references. No final/public qualification. See [C1 Private V11 Explorer](C1-Private-V11-Explorer). Dated evidence below retains its original scope.

The Node server exposes an HTTP API and built Astro UI assets. In the local profile, the expected URL is `http://127.0.0.1:4321`.

## Key endpoints

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Basic service health |
| GET | `/api/version` | Version and permitted build information |
| GET | `/api/kristals` | Reader catalog and current selection |
| GET | `/api/fleet` | Optional, locally authorized Manager preview |
| GET | `/api/bootstrap` | Registries, Lenses, and capabilities for the selected Kristal |
| GET | `/api/capabilities` | Visible capabilities |
| POST | `/api/query` | Query a selection |
| POST | `/api/facets` | Selection facets |
| POST | `/api/entity` | Entity details |
| POST | `/api/evidence` | Visible assertions/evidence |
| POST | `/api/constellation` | Derived constellation |
| POST | `/api/navigation/plan` | Compute a navigation plan |
| POST | `/api/navigation/project` | Build a bounded projection |

Additional endpoints (SA, Kompiler, metrics, exploration state) may be enabled depending on configuration and scopes. HTTP `404` on an **optional** module may simply mean it is disabled; a Kompiler `503` can indicate an unconfigured dependency.

## Native v11 read API — separate contract

All five routes require the `read` scope. The configured reader is restricted to the local deployment profile and a principal/dataset allowlist; it is not the v6/v10 Reader Policy engine. Dataset and locale are selected explicitly. A `dataset` value in the examples is illustrative, not an automatically installed dataset.

| Method | Route | Query parameters / role |
| --- | --- | --- |
| GET | `/api/v11/catalog` | Allowed datasets and locales |
| GET | `/api/v11/view` | `dataset`, `locale`; bounded non-MESH derived view |
| GET | `/api/v11/neighborhood` | `dataset`, `locale`, `id`; native entity neighborhood |
| GET | `/api/v11/page` | `dataset`, `locale`, `q`, `offset`; paged MESH entities |
| GET | `/api/v11/mesh-neighborhood` | `dataset`, `locale`, `id`, `offset`; paged MESH assertions and referenced presentation records |

The MESH search query is limited to 160 characters; the serialized page is limited to 4,000,000 bytes. A page's `total` is the matching count in this view, not a statement of global semantic completeness. Non-MESH and MESH endpoints are not interchangeable. See [C1 private explorer](C1-Private-V11-Explorer) and [Configuration](Configuration).

## Private C1 in the main explorer

The private C1 selector is not a public catalog. `GET /api/kristals` returns the filtered C1 items and `publication_authorized: false`; `GET /api/fleet` is unavailable. The private path blocks `/api/sa*` and `/api/kompiler/*` with 403. Existing v6/v10 endpoints must not be assumed available for large MESH datasets.

| Method | Route | Request boundary |
| --- | --- | --- |
| POST | `/api/c1/reference` | JSON with native `id` (`KQ` followed by a positive integer) and valid current `context`; derives a source-scoped reference |
| POST | `/api/c1/reference-targets` | Same input; looks up declared reference targets, not inferred equivalence |
| POST | `/api/c1/knowledge` | Same input; only local `local-user` on loopback and explicit knowledge configuration |
| POST | `/api/c1/mesh/search` | MESH selection, current context, `q`, `offset` |
| POST | `/api/entity` | MESH selection, native `id`, current context, optional window offset |
| POST | `/api/constellation` | MESH selection, direct entity focus, `lensRef: type:kristal_entity`, `c1Neighbors: true`; limit 3–25 (default 24) |

The three reference/knowledge routes limit the JSON body to 8,192 bytes. MESH bootstrap reports paging, counts and capabilities, with `canonical_admission: false` and `publication_authorized: false`. Unsupported MESH operations return 404; invalid focus/context is rejected, rather than silently substituting a historical pack. Context belongs to the selected generation and principal: reacquire bootstrap when the selection changes.

**Source authority:** `server/index.mjs`, `server/integrations/c1-mesh-pages.mjs` and the native reader configuration. These are static route observations, not a live HTTP qualification.

## Minimal example

```powershell
Invoke-RestMethod http://127.0.0.1:4321/api/health
Invoke-RestMethod http://127.0.0.1:4321/api/kristals
```

In neutral mode, no Kristal is initially selected. The client handles selection; the presence of the catalog does not mean that every specialized reader's `bootstrap` is already ready.

## Security, context, and errors

- Roles filter visible content; scopes filter API actions.
- For nonlocal deployments, use the authentication mechanisms provided by the project.
- The server enforces Host/Origin controls, size limits, and Reader Policy.
- Structured errors typically include `error.code`, `error.message`, and `requestId`. Do not display sensitive details from private sources.

Refer to `docs/24-api-contracts.md` for request/response schemas. This wiki does not replace JSON Schemas or tests.
