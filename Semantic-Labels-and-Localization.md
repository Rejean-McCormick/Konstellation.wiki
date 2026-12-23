# Semantic Labels and Localization

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** Manager verifies membership, state identity and pinned commits. Full reads declared native v11 graphs from exact Git blobs and reuses verified Light R3 observations for the 50 non-graph catalogue forms; no fabricated graph or canonical copy. The private ML6 route uses existing diK/R6 evidence and shared Light reading modules, preserving labels, evidence and marked English fallback; original source text remains available and no fabricated translation is permitted. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


> **December 7, 2026 update:** December 7: 1.0.0-rc.2 now supports private native v11 exploration in the historical main UI, paged MESH and declared cross-Kristal references. No final/public qualification. See [C1 Private V11 Explorer](C1-Private-V11-Explorer). Dated evidence below retains its original scope.

> **Readably presented does not mean semantically verified.** This page documents the October 17, 2026 **French-display patch** to Konstellation; it is written in English to match this wiki.

## Why the display layer exists

Kristals, derived graph packs, and Wikidata legitimately use stable machine identifiers (`P138`, `Q…`, `academicien_sur_liste_publiee`, `not_evaluated`). These codes should remain available for provenance, but most exploration surfaces should show grounded, readable labels.

The current implementation is in **`src/lib/semantic-display.mjs`**, used by the local v10 reader and the user interface. It adds a **bounded, explicit French mapping**, not an automatic translation service or a new semantic contract. All original predicates, entity references, statuses, and underlying assertions remain unchanged.

## Examples from the patch

| Source identifier or status | Current French display | Meaning / caveat |
| --- | --- | --- |
| `P138` | **Nommé d’après** | Explicit Wikidata property mapping |
| `P50` | **Auteur** | Explicit Wikidata property mapping |
| `academicien_sur_liste_publiee` | **Source attestant une inscription sur une liste d’académiciens** | Source-oriented; not independent certification of membership |
| `saintete_reconnue` | **Source relative à la sainteté reconnue** | Does not turn a source into an authenticated fact |
| `historic_author_reference` | **Référence d’auteur historique** | Domain predicate label |
| `pontificat_recense` | **Pontificat recensé** | Domain predicate label |
| `wikidata_identity · Albert le Grand` (open research hypothesis) | **Identité Wikidata proposée · Albert le Grand** | Still **unverified**; display change only |
| `not_evaluated` | **Non évalué** | Status text; not upgraded to validated |
| `unspecified` | **Non précisé** | Missing/unspecified status |
| `read_only_local_projection` | **Projection locale en lecture seule** | Access/presentation mode |

**Unknown codes remain unresolved.** For example, an unknown `P9745` becomes **« Propriété Wikidata P9745 (libellé indisponible) »**. A bare `Q…` is not automatically converted to a person's name: its fallback is **« Élément Wikidata Q… (libellé indisponible) »**. An unfamiliar domain predicate may receive a readable formatting fallback, but **not a guessed definition**.

## Where the changes appear

- **Relationships:** labels in the derived Catho relation registry use explicit French display names while preserving their original predicates and upstream references.
- **Facets:** empty facets and the routine `v9:node_kind` facet are hidden during normal exploration; an already-active filter is kept visible.
- **Entity inspector:** human-readable status strings appear in ordinary view. Technical references remain accessible under the provenance / technical-details disclosure, subject to Reader Policy.
- **Constellation:** `v9:node_kind` metadata no longer dominates recommended conceptual relationship groups. The underlying metadata and assertions are not deleted.
- **Open-research items:** known diagnostic prefixes receive non-assertive wording, explicitly preserving their candidate nature.

## Localization boundary

**Historical French-display patch, not full multilingual support.** The dictionary described here targeted French relation and status display; the current ML6 route is described in the dated checkpoint above. Wikidata work titles, source-language names, unknown properties, and domain-specific values may remain in English, Spanish, Latin, or as unresolved codes. There is no claim of a global locale switch or automatic translation of every Kristal.

A trustworthy longer-term approach would rely on **versioned, source-backed localized labels** and clear language fallback, but that remains a **future direction**, not a feature certified in this patch. Arketype, Manager, and Discovery do not automatically authorize or validate a translation.

## Validation and boundaries

The October 17 test report records **15/15 targeted tests passing**. In Catho, 4,527 entities and 13,217 assertions were preserved, and two observed `P138` edges displayed **« Nommé d’après »**. These checks do **not** establish historical truth, completeness of translations, full Windows UI qualification, or semantic identity equivalence.

See [[Astrolabe and Search|Astrolabe-and-Search]], [[Kristal Catho|Kristal-Catho]], [[Architecture|Architecture]], and [[Testing and Qualification|Testing-and-Qualification]].

## December 8 — UI locale and KU3 incoming navigation

The main Explorer now chooses a supported UI locale in this order: explicit `ui` URL parameter, saved preference, browser language list, browser language, then English. Tags are normalized and may fall back to a supported base language. The C1 profile uses its own allowed locales. Initial selection is not persisted as an explicit user choice; deliberate selection updates the saved preference and existing `ui` URL parameter (and `ku3_locale` for private C1).

A KU3 incoming target is accepted for navigation only in the private C1 profile on loopback, with an available dataset, a syntactically valid KQ, a 64-hex graph digest and a supported `ku3_locale`. An explicit supported `ui` overrides that display preference. The authenticated reader still validates the target; UI preferences do not admit a lexical layer, establish identity or bypass authorization. No browser or cross-reader runtime test was executed for this V11.1 update.

Source: `src/components/Explorer.svelte`.
