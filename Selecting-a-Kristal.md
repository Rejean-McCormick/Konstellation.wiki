# My Kristals — Choose What to Open

## Reader selection workflow (source FR)

> Source: `docs/52-lecture-utilisateur-et-audit.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Utilisation

Dans Mes Kristals, rechercher un nom, choisir une carte puis ouvrir le lecteur. Les informations de provenance du catalogue, les références et les filtres techniques sont disponibles sur demande. La disponibilité signifie qu'un lecteur est configuré, pas que son contenu canonique est entièrement accessible, qualifié ou publié.

Lorsque la perspective expose uniquement les états ou artefacts du lecteur local v10, Konstellation affiche une explication et propose **Examiner la structure technique**. Cette perspective reste accessible, mais ne propose plus Koreograph. Pour un lecteur mixte, les perspectives de connaissances sont préférées à l'ouverture; les perspectives techniques restent dans un groupe séparé. Le lecteur d'hébergement GitHub v10 est explicitement technique. Aucune classification n'est déduite du nom d'un domaine, d'une URN ou d'un texte libre. Les autres vues conservent leurs garanties de provenance et leurs limites.

## Neutral landing page

Konstellation starts with no active Kristal. **My Kristals** is the entry point. The client requests `GET /api/kristals`, explicitly selects an available reader, and requests a new `bootstrap` for the chosen Kristal.

### What the catalog recognizes

- The **parent directory** configured by the operator (`directory`).
- **Immediate subdirectories** containing `kristal.workspace.json`; no recursive search and no unrestricted access to a path entered in the browser.
- Whether the local reader can inspect the state; an entry that fails inspection can remain listed but **unavailable**.
- For certain Kristals, an optional `readModels` recipe for reading a **derived projection**; Catho is the first configured example.

An entry marked “available” means **readable by the configured adapter**, not “C1-qualified,” “published,” or “approved by Manager.”

## Select and switch

1. In **My Kristals**, select a card.
2. Review its source, availability, and displayed read status.
3. Click **Open in Explorer** if a reader is available.
4. Use perspectives, queries, and Explorer views.
5. Return to **My Kristals** to choose another corpus.

An entry originating **only from a Manager inventory** is not automatically openable without a matching authorized reader. The hosted v10 view may display technical topology without decoding domain knowledge.

## Data modes that must not be confused

| Source | Interpretation |
| --- | --- |
| Local v10 reader | Inspects a selected workspace and reads the bytes needed to open it |
| Manager inventory | Operational observations, potentially enriched with diagnostics; not permission to read |
| Authoring Kit Discovery | Noncanonical reader guidance and metadata freshness |
| Hosted v10 collection | GitHub manifests and structure; specialized semantic reading not guaranteed |
| Théophile corpus | Historical/demo data, not a mandatory corpus |

## Handling local references

The browser cannot choose an arbitrary Windows path. The server determines the root through `config/local-catalog.json`. Operators should edit this file under their own control, then **restart** Konstellation.

See [[Configuration|Configuration]], [[Manager and Discovery|Manager-and-Discovery]], and [[Kristal Readers|Kristal-Readers]].
