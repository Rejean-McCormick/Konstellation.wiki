# Perspectives, Lenses, Plans, and Renderers

## What does each component do?

- **Perspective:** the kind of object to explore; the choice can be informed by the open corpus.
- **QuerySpec:** describes a selection and its filters.
- **Lens:** defines a reading angle compatible with the selected kind, without changing assertions.
- **Reader Policy:** determines which information is visible.
- **Navigation Affordances:** structural hints about useful paths and representations.
- **NavigationPlan:** recommended views with reasons and limitations.
- **Projection DTO:** bounded, derived data prepared for a renderer.
- **Renderer Registry:** controlled set of available visualizations.

## Representation families

| View | Justified use |
| --- | --- |
| List / table | General browsing, catalogs, filters |
| Constellation / graph | Relationships actually declared among entities |
| Timeline / lineage | Explicit dates, states, or transmissions |
| Tree | Hierarchical organization when present in the data |
| DAG / dependencies | Declared prerequisites or chains of evidence |
| Flow / states | Processes and conditional transitions |
| Causal loops | **Explicitly** represented causality and feedback |
| Matrix | Comparing dimensions or measurements |
| Traceability | Sources, assertions, and provenance |
| Multiscale | Connected layers and memberships |
| Spatial | Location only when coordinates/places are available |

A Kristal may support several views. There is **no requirement to produce a visually spectacular view**. Fallback lists or tables are appropriate when the data does not justify a specialized renderer.

## Readable relationships and technical facets

Konstellation's current French semantic-display patch changes **presentation**, not graph semantics. Known predicates such as `P138` receive readable French labels, unknown property codes remain visibly unresolved, and routine `v9:node_kind` information is de-emphasized in the constellation. Facets with no values are normally hidden unless the user has an active filter. The original relation identifier must remain available to readers inspecting provenance.

These are **current heuristics**, not a guarantee that every rendered edge names a domain entity instead of a metadata property. Consult [[Semantic Labels and Localization|Semantic-Labels-and-Localization]] and [[Astrolabe and Search|Astrolabe-and-Search]].

## Security and performance constraints

Renderers must be selected from the controlled registry. External `navigationHints` cannot execute JavaScript, inject an arbitrary component, or expand permissions. Projections may be truncated; respect `truncated`, `nextCursor`, and resource budgets.

Detailed sources: `docs/03-navigation.md`, `docs/15-adaptive-navigation.md`, `docs/17-renderer-registry.md`, `contracts/navigation-plan.schema.json`, `contracts/navigation-projection.schema.json`.

## Référence propriétaire — snapshot du 7 décembre 2026

K11 scoped evidence, not universal accessibility certification.

### K11 — Intégration transversale aux vues adaptatives

`SemanticAuditView.svelte` est monté **une seule fois** dans `AdaptiveProjectionView.svelte`, qui distribue les projections vers les dix familles spécialisées : chronologie, arbre, DAG, parcours, rétroaction causale, matrice, flux d'état, traçabilité, multiscale et spatial. Aucun renderer ne fabrique son propre statut de qualification.

L'affichage présente un intitulé textuel accessible, un statut lisible, le caractère partiel ou refusé, la portée de la règle et les références exactes des assertions déjà visibles. Une version accessible en texte reste disponible indépendamment des couleurs et coordonnées. Les trois autres modes génériques d'exploration ne reçoivent pas artificiellement de nouveau renderer sémantique; ils conservent leur comportement neutre.

**La vérification manuelle navigateur** doit contrôler la navigation clavier, les lecteurs d'écran, le zoom, les contextes restreints, les langues, la troncature, le contraste et le fallback tabulaire. `npm run build` ne remplace pas cette validation visuelle et accessible.

Source du dépôt : `docs/48-k11-rendus-accessibles.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
