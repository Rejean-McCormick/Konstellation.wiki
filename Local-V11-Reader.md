# Framework v11 — Optional Local Reader

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** Manager verifies membership, state identity and pinned commits. Full reads declared native v11 graphs from exact Git blobs and reuses verified Light R3 observations for the 50 non-graph catalogue forms; no fabricated graph or canonical copy. The separate C1 correction adds stable direct-neighbor paging and focus retention with optional neighborPage response; its explicit reader authorization and 20-dataset limit remain in that profile, not normal ML6. The two routes must not be conflated. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


> **December 7, 2026 update:** December 7: 1.0.0-rc.2 now supports private native v11 exploration in the historical main UI, paged MESH and declared cross-Kristal references. No final/public qualification. See [C1 Private V11 Explorer](C1-Private-V11-Explorer). Dated evidence below retains its original scope.

**In Konstellation `1.0.0-rc.2` this is a separate, opt-in, local-only preview.** It does not upgrade the neutral v10 reader, migrate v9 or v10 states, or alter any Kristal canon. See repository `docs/34-v11-local-reader.md` for the detailed setup and `docs/VALIDATION_V11_LOCAL_PREVIEW_2026-10-27.md` for dated validation claims.

## Architecture

```text
GET /v11 (Astro/Svelte page)
  -> GET /api/v11/catalog and /api/v11/view
  -> local principal + read scope + explicit dataset/locale allowlists
  -> exact-pinned Integration Pack 0.3.0-alpha.1
  -> exact-pinned Framework 11.0.0-draft.4 inputs
  -> validated derived view envelope, never canonical mutation
```

The code lives in `server/integrations/kristal-v11.mjs`, `server/integrations/kristal-v11-envelope.mjs`, `src/pages/v11.astro`, `src/components/V11Reader.svelte` and `tests/kristal-v11-reader.test.mjs`.

## Before enabling it

- Keep Konstellation on Node.js **24.15.0+**, and install Python **3.11+** and `jsonschema`.
- Obtain the exact pinned Framework **`11.0.0-draft.4`** and Integration Pack **`0.3.0-alpha.1`** repositories separately. They are **not** in the supplied Konstellation source ZIP.
- Base your **private** configuration on `config/v11-reader.local.example.json`. Set absolute `framework_root`, `integration_pack_root`, and paths for each dataset's `registry`, `graph`, `crosswalk` and `catalog`. Declare dataset IDs, locale choices and `principals` explicitly.
- Verify that **every allowlisted principal is authorized for the entire dataset**. This preview has no per-assertion Reader Policy evidence.
- Use the `local` deployment profile and loopback; `lan`, `shared`, and `public` are rejected.

Example PowerShell setup:

```powershell
$env:KONSTELLATION_DEPLOYMENT_PROFILE = 'local'
$env:KONSTELLATION_V11_CONFIG = 'C:\private\v11-reader.local.json'
$env:KONSTELLATION_ALLOWED_HOSTS = 'localhost,127.0.0.1,[::1]'
# Restore a matching committed package-lock.json first, then:
npm ci
npm run build
npm start
```

Open `http://127.0.0.1:4321/v11`. Without a verified lockfile, `npm ci` cannot be used; the source snapshot contains no `package-lock.json`. See [[Windows Installation|Windows-Installation]] for the distinction between development startup and a qualified release build.

## API and display

| Endpoint | Result |
| --- | --- |
| `GET /api/v11/catalog` | Allowed dataset IDs, titles and locales; no private paths |
| `GET /api/v11/view?dataset=framework-demo&locale=fr-CA` | Derived assertions, source fingerprints and presentation/lexical coverage |
| `GET /api/v11/neighborhood?dataset=framework-demo&locale=fr-CA&id=KQ1001` | Entity-centric KQ/KP/KA/KS and source references |

The `framework-demo` ID is **an example** from the supplied configuration, not an always-on dataset. All endpoints require `read` scope and local principal allowlisting. Configuration absence produces 404; unallowed principals receive 403; unknown IDs or locales return 404.

Entity and property identities remain `KQ…` / `KP…`; assertions and sources remain `KA…` / `KS…`. Accepted Wikidata `Q…` / `P…` exact matches are **external mappings**, never replacements. Lexical statuses `direct`, `fallback`, `missing` are explicit. No missing translation is synthesized, and the UI currently uses French labels despite this English wiki.

## Security and validation

The backend verifies the Integration Pack script hash, its Framework pin manifest and the 13 declared Framework file hashes. Read requests run the Python integration without a shell and revalidate its envelope. Input paths are operator-configured, **never HTTP-provided**. The source files are read-only. Source integrity is *not* a proof of semantic authority, qualified publication, or per-assertion access control.

```bash
node --test tests/kristal-v11-reader.test.mjs
```

To enable the test against external checkouts, set `KRISTAL_FRAMEWORK_ROOT` and `KRISTAL_INTEGRATION_PACK_ROOT` (optionally `KRISTAL_PYTHON`). Otherwise its real-source test is **skipped**. The dated validation report records a targeted 6/6 run with those checkouts; it does not establish a complete Node 24/Windows/Playwright or final-release qualification. See [[Testing and Qualification|Testing-and-Qualification]].

To disable, remove `KONSTELLATION_V11_CONFIG` and restart. No migration rollback is needed.
