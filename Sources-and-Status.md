# Sources, Traceability and Editorial Status

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** Manager verifies membership, state identity and pinned commits. Full reads declared native v11 graphs from exact Git blobs and reuses verified Light R3 observations for the 50 non-graph catalogue forms; no fabricated graph or canonical copy. The 11 December KU1–KU9 private qualification records the earlier 20 semantic-Kristal inspector/search and gateway chain; its 43,974 notion occurrences are not the total current ML6 catalogue. Current ML6 does not imply a fresh semantic qualification. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


> **December 7, 2026 update:** December 7: 1.0.0-rc.2 now supports private native v11 exploration in the historical main UI, paged MESH and declared cross-Kristal references. No final/public qualification. See [C1 Private V11 Explorer](C1-Private-V11-Explorer). Dated evidence below retains its original scope.

**Wiki edition: October 27, 2026 (English).** This edition was checked against the **user-supplied `Konstellation_Code_snapshot(4).zip`**, containing `package.json`, application/server source, contracts, tests, configuration and repository `docs/`. The pre-existing local wiki came from `KOA_DOCS.zip`, `repos/Konstellation/wiki/voisin-Konstellation.wiki/`.

## Current authoritative source hierarchy

1. **Source implementation and tests:** `server/integrations/kristal-v11.mjs`, `server/integrations/kristal-v11-envelope.mjs`, `server/index.mjs`, `src/pages/v11.astro`, `src/components/V11Reader.svelte`, `tests/kristal-v11-reader.test.mjs`.
2. **Explicit local configuration:** `config/v11-reader.local.example.json`, `config/local-catalog.json`, `config/active-reader.json`, `server/config.mjs`, `Konstellation.cmd`.
3. **Project version and docs:** `package.json` (`1.0.0-rc.2`), `README.md`, `docs/README.md`, `docs/34-v11-local-reader.md`, `docs/VALIDATION_V11_LOCAL_PREVIEW_2026-10-27.md`, `docs/IMPLEMENTATION.md`, `docs/VALIDATION-v1.0-RC.md`.
4. **Earlier v10 / semantic-display context:** `docs/33-kristal-v10-local-reader.md`, `docs/37-semantic-display-fr-2026-10-17.md`, `src/lib/semantic-display.mjs`, `server/integrations/kristal-local-v10.mjs`.

## Precise confidence and boundaries

| Claim | Evidence / qualification |
| --- | --- |
| Application code version is RC2 | Directly read from current `package.json` |
| Optional `/v11` UI and 3 API routes exist | Directly inspected in current Svelte/Astro/server source |
| v11 pins a Framework draft.4 and Integration Pack alpha.1 | Declared in the current reader source and its dated repository validation report |
| Exact external Framework/Pack sources are available in this task | **Not established**: those external checkouts were not supplied here |
| New local v11 tests pass against actual external repositories here | **Not claimed**: optional test requires external checkouts |
| Current ZIP includes a release lockfile | **No**: `package-lock.json` absent |
| Full Node 24, Astro, Playwright and release qualification | **Not established** by this documentation edition or the dated validation report |
| Remote GitHub wiki or Windows checkout updated | **No**: this is an offline file update package |

The **earlier October 16–17 local reader and French semantic-display reports** remain historical evidence, not the most recent source baseline for the October 27 edition. Framework v10 `10.0.0-draft.3.2` applies to the traditional local v10 reading path; Framework v11 `11.0.0-draft.4` applies **only** to the separate pinned opt-in preview.

## Editorial rules

- Never describe `implemented`, `experimental`, `validated`, `qualified`, `published` and `authorized` as interchangeable states.
- Do not infer live GitHub state, cross-repository compatibility, or external pin validation solely from this source ZIP.
- Do not expose real private repository paths, dataset content, credentials or Manager inventories in a published wiki without explicit review.
- Update current guides and status when verified source behavior changes; retain historical qualification reports as dated records.

See [[Contracts and Versions|Contracts-and-Versions]], [[Framework v11 Reader|Local-V11-Reader]], and [[Testing and Qualification|Testing-and-Qualification]].
