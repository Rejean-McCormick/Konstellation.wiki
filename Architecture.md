# Konstellation Architecture

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** Manager verifies membership, state identity and pinned commits. Full reads declared native v11 graphs from exact Git blobs and reuses verified Light R3 observations for the 50 non-graph catalogue forms; no fabricated graph or canonical copy. The separate C1 correction adds stable direct-neighbor paging and focus retention with optional neighborPage response; its explicit reader authorization and 20-dataset limit remain in that profile, not normal ML6. The two routes must not be conflated. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## Historical bounded native v11 path (private C1; separate from current ML6)

The historical `/` shell is the main explorer for both established readers and the private native v11 path. The optional `/v11` surface remains diagnostic; do not duplicate the application. C1 selects a dataset ID and locale from the authorized catalog, obtains a bound bootstrap context and reads neighbors/qualifiers/sources without mutating the canonical graph.

```text
Private configuration + validated upstream pins
  -> authorized dataset catalog /api/kristals
  -> /api/bootstrap (dataset + locale header)
  -> context-bound /api/constellation (focus, lens, page)
  -> declared references -> destination bootstrap + reference check
  -> destination read, still non-authoritative
```

MESH is browsed through paginated neighborhoods and inventory search, not by transmitting the full graph. `V11_PAGED_REQUIRED` refuses unbounded reading. The older v9/v10 discovery and preview documentation remains valid for those separate paths. diK decision-profile `/0.2` is documented design only: even a single/pinned derived view is not active canonical revision selection.

The 7 December local guide reports 37 targeted tests and build, plus four language contract tests. This is historical local evidence, not a newly executed test or release gate. See [C1 Private V11 Explorer](C1-Private-V11-Explorer).

**Source basis (7 December snapshot):** `Konstellation/docs/ai/USAGE_C1.md`; `Konstellation/docs/DIK_FEDERATION_V02_BOUNDARY.md`; `Konstellation/server/index.mjs`; `Konstellation/tests/c1-mesh-explorer-engine.test.mjs`. Source inspection only; no fresh test run.

## Functional boundaries

```text
  Local / hosted Kristal (external sources and contracts)
          |
          v
  Selector / Adapter / Reader Policy
          |
          v
  Read normalization into a consumable pack
          |
          v
  Noncanonical semantic-display labels (known French mappings)
          |
          v
  Query and facet engine
          |
          v
  Visible-structure profiler → NavigationPlan
          |
          v
  Projection DTO → Renderer Registry
          |
          v
  Astro/Svelte shell → Explorer, Astrolabe, My Kristals
```

A reader can expose **relationships and facets** without gaining authority over canonical files. A navigation plan expresses *how to view* content, not *what is true*.

## Distinct Framework v11 preview

```text
Explicit, private v11 config and local allowlist
    -> exact-pinned Framework v11 + Integration Pack Python validation
    -> validated derived v11 envelope
    -> /api/v11/* -> isolated /v11 UI
```

This **does not traverse** the traditional v6/v10 Reader Policy, navigation plan or renderer pipeline, and therefore must **never** be described as offering per-assertion read-policy protection. It is local-only and authorizes **complete configured datasets** to explicitly allowed principals. See [[Framework v11 local reader|Local-V11-Reader]].

## Repository layout

| Location | Responsibility |
| --- | --- |
| `src/pages/index.astro` | Astro page |
| `src/components/Explorer.svelte` | Navigation, Kristal selection, main interface |
| `src/components/MyKristals.svelte` | Listing and opening accessible entries |
| `src/components/Astrolabe.svelte` | Orientation search |
| `server/index.mjs` | Local server, endpoints, filtering, reading runtime |
| `server/integrations/` | Readers, Manager, Discovery, external integrations |
| `server/navigation/` | Profiling, planning, projection, registry |
| `server/engine.mjs` | Queries, facets, entities, visible links |
| `server/pack.mjs` | Pack validation against schemas |
| `src/lib/semantic-display.mjs` | Presentation-only French labels, status text, and Astrolabe ranking helpers |
| `contracts/` | JSON Schemas |
| `config/` | Local reader configurations |
| `tests/` | Unit, API, security, E2E tests |
| `docs/` | Project standards, ADRs, guides, validation reports |

## Invariants

1. **Never mutate a Kristal's canon** through a read operation.
2. Apply **Reader Policy before deriving** results, counts, explanations, and visualizations.
3. **Never infer authority** from a name, Arketype classification, or Manager status.
4. **Bounded checks** on inputs, file paths, graphs, results, and projections.
5. **Separate** discovery, reading, qualification, authorization, publication, and activation.
6. Use **exact revisions and commitments** when making provenance or integrity claims.
7. **Human-readable labels are not new facts:** never replace raw identifiers, epistemic status, or provenance with a translated display string.

Source documents: `docs/00-decisions.md`, `docs/01-architecture.md`, `docs/04-knowledge-semantics.md`, `docs/15-adaptive-navigation.md`, `docs/19-security.md`, and `docs/adr/`.

See [[Kristal Readers|Kristal-Readers]] and [[API|API]].
