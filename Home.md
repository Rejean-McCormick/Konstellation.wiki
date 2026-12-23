# Konstellation — Working Wiki

<!-- koa-wiki-source-review-20261223:begin -->
> **Source review — 23 December 2026.** The normal Full reader now uses the Manager current federation of 127 Kristals across 45 repositories, with six languages; C1’s historical bounded 20-dataset profile remains separate.
>
> **Version/scope: ** 1.0.0-rc.2 (current private ML6 reading; historical C1 separately). See [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23) for sources, limitations and dated evidence.
<!-- koa-wiki-source-review-20261223:end -->

> **December 7, 2026 snapshot update.** December 7: 1.0.0-rc.2 now supports private native v11 exploration in the historical main UI, paged MESH and declared cross-Kristal references. No final/public qualification.

- [C1 Private V11 Explorer](C1-Private-V11-Explorer)
- [Architecture multilingue cible](Architecture-multilingue-cible)

> **Explore authorized Kristal knowledge without changing its canon.**

**Historical baseline: October 27, 2026; private C1 update: December 7, 2026.** Konstellation is `1.0.0-rc.2`. Final `1.0.0` has **not** passed the required release gates. This wiki describes the actual source snapshot and its **optional experimental** readers, not a validated GitHub release or a live Windows installation.

## Architecture reading path

[Architecture](Architecture) · [Exploring knowledge](Exploring-Knowledge) · [Security and privacy](Security-and-Privacy)

## Choose your reading path

| Path | What it reads | Status and boundaries |
| --- | --- | --- |
| **[[My Kristals|Selecting-a-Kristal]]** → **[[Explorer|Exploring-Knowledge]]** | Authorized local workspaces via `kristal-local-catalog-v10`, underlying v9 semantic states, optionally declared derived graphs | Neutral Windows launcher; experimental local reader, not canonical publication |
| **[[Framework v11 local preview|Local-V11-Reader]]** (`/v11`) | Exact-pinned Framework `11.0.0-draft.4` + Integration Pack `0.3.0-alpha.1` derived view | **Separate opt-in**, local-only, dataset-level allowlist; no v6/v10 conversion or per-assertion ACL |
| **[[Hosted v10|V10-Hosting]]** | Hosted network/index structure | Hosting discovery is not automatically semantic reading or activation |

## Start here

- [[Quick Start|Quick-Start]] and [[Windows Installation|Windows-Installation]] — launch and select a local Kristal.
- [[Framework v11 Local Reader|Local-V11-Reader]] — enable `/v11` securely, verify pins and inspect API behavior.
- [[Explore Knowledge|Exploring-Knowledge]] — facets, perspectives, projections, provenance.
- [[Astrolabe and Search|Astrolabe-and-Search]] — orientation search and limitations.
- [[Semantic Labels and Localization|Semantic-Labels-and-Localization]] — bounded French display mappings for the traditional reader.
- [[Kristal Catho|Kristal-Catho]] — example workspace, without moving its canonical files.
- [[Troubleshooting|Troubleshooting]] — common errors and missing prerequisites.

## Release and source status

| Component | Documented state |
| --- | --- |
| Konstellation | `1.0.0-rc.2`, as declared by `package.json` |
| Traditional local reader | v9 state in proposed Framework v10 `10.0.0-draft.3.2`; neutral selector uses `config/local-catalog.json` |
| Framework v11 preview | Implemented in source and tested in a dated validation report; isolated `/v11`, exact external pins, **local-only and opt-in** |
| Manager/Discovery | Operational assistance and bounded, authorized inventory display; never a permission or semantic certificate |
| French semantic display | Scoped October 17 label/search presentation improvements; not a universal translation service |
| Final `1.0.0` qualification | **Not achieved**; supported Node toolchain, matching committed lockfile, full build/Playwright and release gates remain prerequisites |

**No `package-lock.json` is present in the supplied Konstellation source ZIP.** Release-oriented `npm ci` instructions require restoring the *matching committed* file first. The Windows launcher may use `npm install` for first-time development setup; this is not evidence of a reproducible release build.

## Browse the wiki

| Learn | Configure | Verify |
| --- | --- | --- |
| [[Architecture|Architecture]] | [[Configuration|Configuration]] | [[Testing|Testing-and-Qualification]] |
| [[Kristal Readers|Kristal-Readers]] | [[Local v11|Local-V11-Reader]] | [[Security|Security-and-Privacy]] |
| [[Contracts and Versions|Contracts-and-Versions]] | [[API|API]] | [[Sources and Status|Sources-and-Status]] |
| [[Perspectives and Renderers|Perspectives-and-Renderers]] | [[Manager and Discovery|Manager-and-Discovery]] | [[History|History-and-Migration]] |

The repository's `docs/`, `contracts/`, implementation and tests take precedence over this introductory wiki. Nothing here grants permission to publish or modify a Kristal.
