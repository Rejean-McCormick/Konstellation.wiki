# Reader and Server Configuration

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** Manager verifies membership, state identity and pinned commits. Full reads declared native v11 graphs from exact Git blobs and reuses verified Light R3 observations for the 50 non-graph catalogue forms; no fabricated graph or canonical copy. The separate C1 correction adds stable direct-neighbor paging and focus retention with optional neighborPage response; its explicit reader authorization and 20-dataset limit remain in that profile, not normal ML6. The two routes must not be conflated. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## Neutral selector: `config/local-catalog.json`

Minimal example, without a Kristal-specific recipe:

```json
{
  "adapter": "kristal-local-catalog-v10",
  "directory": "C:/mycode/Kristal/locals",
  "readModels": {}
}
```

- `directory` is a **parent directory**, not the path to one Kristal.
- `readModels` is an optional dictionary of read recipes keyed by **subdirectory name**.
- `presentation.kindLabels`, `predicateLabels`, `preferredKind`, and `featuredKinds` are **noncanonical UI preferences**. They do not establish identity, membership, or validation.
- The current French relation-name fallback comes from `src/lib/semantic-display.mjs`. An explicit, independently meaningful configured label can take precedence. Neither mechanism changes original relation IDs or source commitments.
- The October 17 patch did not establish automatic translation. The December 8 Explorer supports explicit UI locale selection; see [Semantic Labels and Localization](Semantic-Labels-and-Localization). Names of works in the source language may remain untranslated.
- `node-edge-json/1` model paths are relative to the selected workspace.

The legacy `config/active-reader.json` configures Catho **directly**. It is **not** the configuration used by the neutral `Konstellation.cmd` launcher.

## Main environment variables

| Name | Role |
| --- | --- |
| `KONSTELLATION_BACKEND_CONFIG` | Explicitly select a reader configuration |
| `KONSTELLATION_DEPLOYMENT_PROFILE` | `local`, `lan`, `shared`, or `public` |
| `HOST` | Network interface; `127.0.0.1` recommended for local use |
| `PORT` | HTTP port (`4321` in the provided launcher) |
| `KONSTELLATION_ENABLE_MY_KRISTALS` | Enable the local Manager preview when applicable |
| `KONSTELLATION_FLEET_EXPORT` | Optional Manager inventory export file |
| `KONSTELLATION_FLEET_POLICY` | Explicit access policy for that export |
| `KONSTELLATION_DISCOVERY_CATALOG` | Optional small, projected and filtered Discovery catalog |
| `KONSTELLATION_LOCAL_PRINCIPAL` | Local principal identity |
| `KONSTELLATION_AUTH_TOKENS` | Tokens and scopes for nonlocal profiles |

**Important:** the neutral local selector works **without** a Manager export, which is a separate integration. Local-file readers are restricted to a private local profile and loopback interface.

## Framework v11 local-only configuration

`KONSTELLATION_V11_CONFIG` optionally points to a **private absolute JSON file** modeled on `config/v11-reader.local.example.json`. It declares exact Framework `11.0.0-draft.4` and Integration Pack `0.3.0-alpha.1` roots, explicit datasets with input files, locales and an allowed-principals list. Its endpoints do not use `KONSTELLATION_BACKEND_CONFIG`, and requests cannot choose arbitrary file paths. `KONSTELLATION_LOCAL_PRINCIPAL` (default `local-user`) must match an allowed principal. The v11 view has **whole-dataset authorization only**, no per-assertion Reader Policy. Do not enable it on `lan`, `shared` or `public`.

This code snapshot **does not bundle** the Framework or Integration Pack checkouts. See [[Framework v11 local reader|Local-V11-Reader]].

## Legacy configurations

Examples under `examples/integrations/` include v6, v10 GitHub, SemantiK, local v10, and historical collection adapters. They demonstrate different interfaces: **do not enable all of them at once**, and do not assume a GitHub catalog automatically opens a Kristal's semantic content.

See [[Windows Installation|Windows-Installation]] and [[Security|Security-and-Privacy]].

## C1 native reader — enforced limits and pin verification

These limits are enforced by `loadV11Config`, `v11View` and the large-view path, not merely deployment advice.

| Constraint | Normal dataset | MESH paged dataset |
|---|---|---|
| Dataset ID | Unique lowercase ID, 1–64 characters | Exactly `mesh-mesh-001` |
| Access mode | No `access_mode` | `mesh-paged/1`, external sidecar required |
| Input file limit | 16,000,000 bytes each | 64,000,000 bytes each |
| External sidecar limit | 16,000,000 bytes | 32,000,000 bytes |
| Native view execution | 45 s, 8,000,000-byte buffer | 360 s, 80,000,000-byte buffer |
| View budget | 50,000 presentation entries / 100,000 assertions | 50,000 presentation entries / 120,000 assertions |

The private JSON config is capped at 256,000 bytes and permits 1–20 datasets, each with 1–40 unique locales. File inputs must be absolute and symlink-free; the Integration Pack script and Framework pin file are independently hashed before checking each pinned Framework file. When external display is enabled, supply `external_observations`, `external_observations_sha256` and `native_locale_by_requested`. External observations are display evidence, not new local identities.

The large view caches one validated native view and one display locale in memory. It rejects a competing validation with a different key while one is pending and checks source fingerprints again before serving results. Native MESH lexical layers must be empty for this cache path. A normal view request to MESH fails with `V11_PAGED_REQUIRED`; use the dedicated paged reader. An unlisted principal is denied. No request-supplied file path, arbitrary flags or Python source is accepted.

Source: `server/integrations/kristal-v11.mjs`, `config/v11-reader.local.example.json`. Static inspection; no private dataset or browser session opened.
