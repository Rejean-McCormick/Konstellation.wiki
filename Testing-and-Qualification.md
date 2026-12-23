# Testing, Validation, and Qualification

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** Manager verifies membership, state identity and pinned commits. Full reads declared native v11 graphs from exact Git blobs and reuses verified Light R3 observations for the 50 non-graph catalogue forms; no fabricated graph or canonical copy. The 11 December KU1–KU9 private qualification records the earlier 20 semantic-Kristal inspector/search and gateway chain; its 43,974 notion occurrences are not the total current ML6 catalogue. Current ML6 does not imply a fresh semantic qualification. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## Independent snapshot check — V11

Ten C1 Node test files were attempted on 2026-12-08: 36 passes, two file-level failures during module loading because `hyparquet` is unavailable. The successful subset includes private external display, mesh pages, cross-Kristal references, projection and navigation checks; a browser, real private datasets and full host engine were not exercised. The two blocked engine files cannot be counted as passing tests.

## Local reader audit and limits (source FR)

> Source: `docs/52-lecture-utilisateur-et-audit.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Audit automatique local

Avec le serveur local démarré, lancer depuis le dépôt :

```powershell
$Out = Join-Path (Get-Location).Path ('artifacts\audit-kristals-' + (Get-Date -Format yyyyMMdd_HHmmss))
node scripts/audit-kristals.mjs --catalogue-prive --out $Out
python scripts/koreograph-visite-layout.py --catalogue-prive --audit (Join-Path $Out 'audit.json') --headless --sans-pause --familles 1 --max-kristals 6 --tempo 0.5
```

L'audit interroge toutes les entrées du catalogue autorisé, sans lire les entrées indisponibles. Pour chaque lecteur accessible, il utilise la politique par défaut. Les vues non techniques sont échantillonnées sur trois perspectives au maximum, une page et un focus par perspective. Les réponses sont validées par les contrats existants; les voisins d'entité doivent appartenir à la vue visible. Une erreur reste une erreur d'observation. Une vue vide ou une absence de voisin dans cet échantillon ne prouve pas une absence canonique.

- `structure-technique` : le lecteur expose une topologie explicitement technique.
- `navigation-observee` : au moins un voisin d'entité non technique est observé dans l'échantillon.
- `entites-observees` : des lignes sont lisibles, sans voisin non technique observé.
- Autres états : limites, absence de résultat visible, lecteur indisponible, observation synthétique ou erreur. Ils ne sont pas promus automatiquement en succès.

Le rapport `audit.json` reste local (identifiants de lecteurs et perspectives). `audit-partage.json` retire ces identifiants, mais conserve les noms de Kristals et les mesures; vérifier sa diffusion. Les captures contiennent les connaissances affichées. Aucun fichier canonique, aucune configuration de lecteur, aucune politique et aucune publication ne sont modifiés. La visite utilise le rapport pour privilégier des lecteurs ayant fourni des résultats, et vérifie aussi une vue technique lorsqu'elle existe. Une famille spécialisée absente n'est pas inventée.

### Limite de livraison

Dans le snapshot `11271813`, la configuration du catalogue ne déclare un modèle `node-edge-json/1` que pour `A-Kristal-Catho`. L'audit sur le serveur réel est nécessaire pour confirmer la couverture. Ouvrir un autre domaine n'implique pas la disponibilité de ses assertions sémantiques. Les modèles de lecture supplémentaires doivent être explicitement configurés, reconstruisibles et vérifiés selon les contrats du propriétaire. Ce correctif ergonomique ne réalise aucune migration automatique des 127 Kristals. La version officielle reste `1.0.0-rc.2` jusqu'aux gates de livraison existants.

## Available repository checks

With a compatible Node.js installation and installed dependencies:

```powershell
npm test
npm run test:ui
npm run build
npm run test:e2e:smoke
npm run test:e2e
npm run check:svelte-structure
npm run check:frontend-security
npm run release:preflight
npm run release:check
```

E2E commands require the appropriate Playwright browser installations and dependencies. The full pipeline is a **qualification condition**; the existence of scripts in `package.json` does not prove they passed on a user's computer.

## Essential neutral-selector regressions

- Starting without an active Kristal does not automatically open Théophile or Catho.
- The catalog lists only authorized immediate subdirectories.
- An incompatible entry appears unavailable and cannot be opened.
- Malicious names, symbolic links, and paths outside the root are rejected.
- Switching Kristals resets queries and rebuilds an authorized context.
- A Manager export never expands read permissions.
- `stale` Discovery is not presented as canon validation.
- Relationships remain schema-compliant with more than 10 source types.
- The interface remains usable on the supported Node/Windows version.

## Validation inherited from previous patches

Targeted unit tests were run while preparing earlier archives, including the local selector, Catho reader, and relationship partitioning. Snapshot documentation records these results, **but no complete Windows/Playwright build was reproduced for this documentation edition**. The wiki therefore makes no claim of release 1.0 certification or cross-repository conformance.

## October 17 semantic-display patch: documented evidence

The accompanying local change report (`RAPPORT_Konstellation_presentation_semantique_FR_2026-10-17.md`) records:

| Check | Reported outcome |
| --- | --- |
| Targeted reader and display tests | **15/15 passed** |
| Svelte structural check | 19 files, no findings |
| Frontend security check | 24 files, no findings |
| Documentation links | 75 documents / 81 links, no findings |
| Catho derived graph | 4,527 entities, 13,217 assertions, 50 relation definitions |
| Catho `P138` presentation | 2 edges labelled **« Nommé d’après »** |

These results are **recorded test evidence from that patch**, not new executions performed by this wiki update. **A full Astro/Svelte build and Windows-browser E2E test were not executed in that report.** Regression tests should include `aquin` versus `Joaquín`, duplicate-title diversity without identity merging, raw-code fallback, facet visibility, and preservation of original predicates and provenance.

## October 27 isolated v11 reader evidence

The source includes `tests/kristal-v11-reader.test.mjs` with envelope validation, refusal behavior and an **optional** exact-pinned external Framework + Integration Pack integration test. The dated `docs/VALIDATION_V11_LOCAL_PREVIEW_2026-10-27.md` records 6/6 targeted checks with external checkouts, 29/29 navigation/security regression checks, 62 Python validation checks, and successful static frontend/doc checks **in that earlier environment**. These are recorded claims, not a full re-run for this wiki edition.

To run the targeted test:

```bash
node --test tests/kristal-v11-reader.test.mjs
```

The real Framework/Pack integration test is **skipped** without `KRISTAL_FRAMEWORK_ROOT` and `KRISTAL_INTEGRATION_PACK_ROOT`; the ZIP in this task does not contain those external sources. Its supplied snapshot also omits `package-lock.json`, so the documented `npm ci`, full Astro/Svelte build, Playwright and release checks are not established. See [[Framework v11 local reader|Local-V11-Reader]].

## Releasing 1.0

Do not tag `1.0.0` until the reproducible lockfile, contracts, tests, build evidence, E2E, benchmarks, security checks, and release manifest satisfy the documented gates. See `docs/25-release-1.0.md`, `docs/VALIDATION-v1.0-RC.md`, and `docs/IMPLEMENTATION.md`.
