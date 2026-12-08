# Astrolabe and Search

## Purpose

Astrolabe is an **orientation search** for the Kristal currently opened in Explorer. It suggests navigation candidates based on visible labels, aliases, and certain descriptions. A search result does **not** assert historical truth, identity equivalence, or a new relation between entities.

## October 17 matching rules

The French-display patch improves the existing orientation helper in **`src/lib/semantic-display.mjs`** and its use in **`src/components/Astrolabe.svelte`**:

1. Normalize case, accent marks, apostrophes, and selected punctuation for matching; preserve the original display text.
2. Favor exact labels and aliases over prefix or whole-word matches, with weaker description matches considered after stronger matches.
3. Respect **word boundaries** instead of finding arbitrary fragments inside larger words. Searching **`aquin`** can match **Thomas d’Aquin** without matching the ending of **Joaquín**.
4. Diversify the initial list by **visible title** so repeated titles do not dominate. Entries retain their distinct IDs, and no entity records are merged.
5. Bound suggestions (the current orientation helper requests up to **16 results**); the returned set is a navigational subset, not an exhaustive semantic search.

## Interpreting a result

A suggested work called *Thomas d’Aquin* is not automatically the same entity as the historical person. A source-language title is preserved when no grounded translation exists. Ranking does not prove a concept is related to the query beyond the actual text it matched.

### Example

| Search | Earlier symptom | Expected behavior with this patch |
| --- | --- | --- |
| `aquin` | Irrelevant works containing **Joaquín** | Word-aware matching favors **Thomas d’Aquin** |
| `Thomas d’Aquin` | Many same-titled notices filled the top results | More varied visible titles; IDs remain separate |
| Unknown `Q…` | Opaque ID | Clearly marked unresolved identifier, not an invented name |

## What is still limited

This is **not** a cross-lingual semantic search, external Wikidata resolver, synonym engine, or historical-entity reconciliation service. The reader cannot invent links, translate all work titles, or guarantee that an exact spelling match corresponds to a particular real-world person. Results still depend on available labels, aliases, allowed scope, and selected corpus.

## If search looks unchanged

Check that the October 17 patch is installed in the active repository, stop Konstellation, restart `Konstellation.cmd` (which rebuilds the UI in the documented local workflow), and test `aquin`. Review logs for stale frontend assets. See [[Troubleshooting|Troubleshooting]] and [[Semantic Labels and Localization|Semantic-Labels-and-Localization]].

## Référence propriétaire — snapshot du 7 décembre 2026

User reading and audit; not publication authority.

### Utilisation

Dans Mes Kristals, rechercher un nom, choisir une carte puis ouvrir le lecteur. Les informations de provenance du catalogue, les références et les filtres techniques sont disponibles sur demande. La disponibilité signifie qu'un lecteur est configuré, pas que son contenu canonique est entièrement accessible, qualifié ou publié.

Lorsque la perspective expose uniquement les états ou artefacts du lecteur local v10, Konstellation affiche une explication et propose **Examiner la structure technique**. Cette perspective reste accessible, mais ne propose plus Koreograph. Pour un lecteur mixte, les perspectives de connaissances sont préférées à l'ouverture; les perspectives techniques restent dans un groupe séparé. Le lecteur d'hébergement GitHub v10 est explicitement technique. Aucune classification n'est déduite du nom d'un domaine, d'une URN ou d'un texte libre. Les autres vues conservent leurs garanties de provenance et leurs limites.

### Limite de livraison

Dans le snapshot `11271813`, la configuration du catalogue ne déclare un modèle `node-edge-json/1` que pour `A-Kristal-Catho`. L'audit sur le serveur réel est nécessaire pour confirmer la couverture. Ouvrir un autre domaine n'implique pas la disponibilité de ses assertions sémantiques. Les modèles de lecture supplémentaires doivent être explicitement configurés, reconstruisibles et vérifiés selon les contrats du propriétaire. Ce correctif ergonomique ne réalise aucune migration automatique des 127 Kristals. La version officielle reste `1.0.0-rc.2` jusqu'aux gates de livraison existants.

Source du dépôt : `docs/52-lecture-utilisateur-et-audit.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).

## KU3 candidate search — distinct from Astrolabe

The Integration Pack now contains an optional local SQLite FTS5 knowledge-search candidate. Its Kon reader links can target a private C1 dataset, KQ, pinned graph digest and display locale. This does not replace Astrolabe's orientation search in the opened Kristal. The private reader's existing authenticated KU2 path must still verify the graph and identity; lexical ranking is not semantic equivalence. See [Semantic Labels and Localization](Semantic-Labels-and-Localization).

Sources: `src/components/Explorer.svelte`, Integration Pack `docs/KNOWLEDGE_SEARCH_CANDIDATE.md`.
