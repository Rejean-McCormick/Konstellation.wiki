# Exploring Knowledge

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** Manager verifies membership, state identity and pinned commits. Full reads declared native v11 graphs from exact Git blobs and reuses verified Light R3 observations for the 50 non-graph catalogue forms; no fabricated graph or canonical copy. The private ML6 route uses existing diK/R6 evidence and shared Light reading modules, preserving labels, evidence and marked English fallback; original source text remains available and no fabricated translation is permitted. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## Native v11 navigation: context before reference

For private C1, discover available datasets through `GET /api/kristals`, select an allowed locale, then obtain `GET /api/bootstrap` with `X-Konstellation-Kristal: <dataset>:<locale>`. A focus is a native entity ID observed in that context, not a Wikidata QID.

To move to another Kristal, request `POST /api/c1/reference-targets` with the current native ID and context. Choose a declared candidate or accepted mapping. Bootstrap the destination independently, call `POST /api/c1/reference`, and compare dataset, namespace, graph, local ID, external ID, mapping ID/status and relation before reading `POST /api/constellation`. `identity_equivalence=false` and `publication_authorized=false` remain mandatory. A stale 409 means bootstrap again; a 403 must not be bypassed.

For large MESH inventories, search with `/api/c1/mesh/search`, then paginate neighborhoods with `/api/constellation` and `meshOffset`. Visible neighbor counts do not describe total corpus size. Global filters and Koreograph for MESH remain unavailable in the local guide. Display fallback-language provenance even for truncated labels; retain the referent when no term exists.

**Source basis (7 December snapshot):** `Konstellation/docs/ai/USAGE_C1.md`; `Konstellation/server/index.mjs`; `Konstellation/tests/c1-mesh-explorer-engine.test.mjs`. Source inspection only; no fresh test run.

## Inside Explorer

Once a Kristal is opened, Konstellation displays a **perspective** (entity type), facets, a list or another suitable representation, and available relationships. The same Kristal may support multiple ways of viewing a selection.

### Suggested workflow

1. **Perspective:** choose a family of objects (e.g., people, works, themes).
2. **Search:** look up visible labels and identifiers.
3. **Refine:** use facets and filters. The French display patch hides empty facets and routine technical node-kind metadata by default, unless a corresponding filter is already active. Hidden UI controls do **not** imply deleted assertions.
4. **Open an item:** inspect the context, links, and exposed sources. Readable French relation labels and statuses are presentation aids; open **Provenance et détails techniques** to inspect raw references when available.
5. **Adaptive navigation:** review suggested views and their explanations.
6. **Share / Save:** save a navigation exploration, **not** a new canonical state.

## Astrolabe and orientation search

Astrolabe provides orientation based on a word, category, or label. In the October 17 patch, the French UI ranks exact terms and whole-word matches ahead of weaker partial matches. Searching for **`aquin`** can match **Thomas d’Aquin** without accidentally matching the end of **Joaquín**. Results with the same visible title are diversified while **their underlying entity identities remain separate**.

A suggestion is a **navigation candidate**, not proof of semantic equivalence or historical evidence. Results are bounded and depend on visible labels, aliases, and available descriptions. Names of works in other languages are not translated by this patch. See [[Astrolabe and Search|Astrolabe-and-Search]].

## Plans and renderers

After Reader Policy, the engine inspects the **visible** structure, identifies *navigation affordances*, proposes a `NavigationPlan`, and passes a bounded projection to an authorized renderer. Depending on the data, available views may include lists, tables, constellations, timelines, trees, dependency graphs, flows, causal loops, matrices, state diagrams, traceability, multiscale, and spatial views.

A graph, timeline, or evidence view must never turn a candidate relationship into truth, a dependency into causation, or a cited source into scientific validation. The October 17 patch prevents the technical `v9:node_kind` relation from dominating the initial constellation suggestions, **without removing it from the underlying assertions**.

User-facing translations are currently implemented as an **explicit, bounded French dictionary** rather than an automatic multilingual translation engine. See [[Semantic Labels and Localization|Semantic-Labels-and-Localization]].

## Catho example

The local reader can offer **People, Works (Wikidata), Historical Themes, Historical Sources, Historical Assertions, and Open Hypotheses** at the entry point. Technical `V9 state` and artifact objects remain accessible; they should not dominate the initial view when a valid derived graph is present.

Learn more: [[Kristal Catho|Kristal-Catho]], [[Perspectives and Renderers|Perspectives-and-Renderers]], [[Security|Security-and-Privacy]].
