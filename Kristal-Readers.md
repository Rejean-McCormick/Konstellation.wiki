# Kristal Readers and Adapter Selection

## Native private v11 reader

> Source: `docs/34-v11-local-reader.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

<!-- koa-c1-docs-20261207:begin -->
> **Actualisation opérationnelle — 7 décembre 2026 :** L’explorateur historique prend en charge la lecture native privée v11, MESH paginé et le passage par références déclarées.  
> **Point d’entrée actuel :** Guide d’utilisation pour les humains et les IA (`docs/ai/USAGE_C1.md`) — commandes, interfaces, choix du périmètre, preuves et limites. Lire ce guide avant de suivre une procédure ancienne. Les états datés, anciens bilans et consignes de reprise ci-dessous restent des archives lorsqu’ils décrivent une situation antérieure ; les contrats, pins, verrous et preuves propriétaires restent applicables. Cette actualisation ne confère aucune qualification indépendante ni autorisation de publication.
<!-- koa-c1-docs-20261207:end -->

# Optional Framework v11 local reader (Konstellation `1.0.0-rc.2`)

### Preserved invariants

- Internal semantic IDs KQ/KP/KA/KS remain distinct from accepted external Wikidata `Q…`/`P…` exact matches.
- Display labels and localization fallback do not certify assertions or add semantic facts.
- Framework and source media remain outside Konstellation; source bytes are not rewritten.
- v6, v10, Catho, Kompiler and the existing Explorer remain separate and unchanged.
- No implicit C1/C2 approval, hosted activation, or automatic dataset authorization.

## Optional Framework v11 reader — isolated path

An **additional experimental reader** exists in the October 27 source (`server/integrations/kristal-v11.mjs`, `src/components/V11Reader.svelte`). It uses the external Integration Pack `0.3.0-alpha.1` and exactly pinned Framework `11.0.0-draft.4`. The private `KONSTELLATION_V11_CONFIG` enables a standalone `/v11` UI and `/api/v11/*` routes for allowlisted datasets and principals. It does **not** convert legacy v6/v9/v10 data, implement per-assertion Reader Policy, or grant publication rights. See [[Framework v11 local reader|Local-V11-Reader]].

## Local v10 reader

The **`kristal-local-catalog-v10`** adapter discovers immediate subdirectories under the authorized root and calls `kristal-local-v10` for the chosen Kristal. The reader checks the presence and structure of local state; it can work **without a domain projection** by showing the topology of declared members.

For explicitly declared derived models, `node-edge-json/1` uses a manifest plus JSON nodes and edges. The manifest must identify its derived status and include the required fingerprint declarations. The reader must validate the files it consumes **at read time**, even if Manager already ran its checks.

## v9 compatibility within Framework v10

- **v9:** semantic states, logical artifacts, identities, and commitments.
- **v10 draft.3.2:** hosted-network architecture, publication, directories, read surfaces, and complementary Discovery profiles.
- **Konstellation RC2:** adapts certain surfaces for navigation but does not universally decode every logical artifact family.

“V9 state” is a legitimate technical view, but it is not an ergonomic landing page for a Catho graph with domain kinds.

## Noncanonical display normalization

The local reader uses `src/lib/semantic-display.mjs` to generate human-facing French labels for known predicates and selected unverified-research titles. It preserves original identifiers in relation/assertion metadata (`originalPredicate`, `upstreamRef`, and related fields) and leaves the canonical Kristal untouched. Presentation preferences may override generic labels when explicitly configured, but they do not redefine relations.

Unknown Wikidata property or item codes receive an explanatory **unresolved** display string rather than an invented translation. Display normalization is **not** identity resolution, epistemic validation, or full internationalization. See [[Semantic Labels and Localization|Semantic-Labels-and-Localization]].

## Hosted v10 reader

The `kristal-v10` / GitHub reader primarily targets **hosting structure**—indexes, manifests, and links—without presuming native domain concepts are available. A hosted entry does not imply activation or full semantic reading.

## v6 reader and normalized packs

The repository retains a v6 compatibility reader and contracts for existing integrations. This does not freeze the development of v10 reading. Local Théophile packs are **demonstration corpora**, not the required model for every Kristal.

## Reference files / modules

- `server/integrations/local-catalog.mjs`
- `server/integrations/kristal-local-v10.mjs`
- `server/integrations/kristal.mjs`
- `server/integrations/kristal-v10.mjs`
- `server/integrations/kristal-v6.mjs`
- `server/integrations/reader-policy.mjs`
- `contracts/upstream/`

See [[Developing a Reader|Developing-a-Reader]] and [[Contracts and Versions|Contracts-and-Versions]].
