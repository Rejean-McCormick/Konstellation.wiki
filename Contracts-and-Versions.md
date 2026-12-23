# Contracts, Versions, and Normative Status

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** Manager verifies membership, state identity and pinned commits. Full reads declared native v11 graphs from exact Git blobs and reuses verified Light R3 observations for the 50 non-graph catalogue forms; no fabricated graph or canonical copy. The 11 December KU1–KU9 private qualification records the earlier 20 semantic-Kristal inspector/search and gateway chain; its 43,974 notion occurrences are not the total current ML6 catalogue. Current ML6 does not imply a fresh semantic qualification. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## Historical Kristal schema copies — V11 pin observation

Four additional upstream files match the corresponding Framework sources byte for byte: v5 `reader-policy`, `runtime-pack-manifest`, `structured-epistemic-state`, and v6 `kristal-state`. This is historical reader contract parity, not a v11 migration or proof of execution. The independent comparison also found two exact SemantiK communication schema copies (see below).

## Communication contract pin — verified against owner bytes (V11)

The supplied Konstellation `contracts/upstream/communication_request.schema.json` and `communication_result.schema.json` match the corresponding SemantiK Architect `schemas/` files **byte for byte (2/2 SHA-256 matches)**. Both are version 1.0 communication schemas. This confirms the two declared schema copies, not the execution of a live realization service, validation of all payloads, language coverage, or a generic v11 ACL. Keep native semantic identity and derived communication separate; recheck the exact upstream files when updating a pin.

## Snapshot contract reference

[Contract shapes in the snapshot](Snapshot-Contract-Reference). Reader/navigation contracts; not a grant to access a private Kristal or write source data.

**Snapshot references:** `contracts/query-spec.schema.json`, `contracts/result-set.schema.json`, `contracts/navigation-plan.schema.json`, `contracts/navigation-projection.schema.json`.


| Component | Reference in the examined sources | Scope |
| --- | --- | --- |
| Konstellation | `1.0.0-rc.2` | Application release candidate; final qualification not achieved |
| Kristal Framework | `10.0.0-draft.3.2` | **Proposed** network standard retaining the v9 state model |
| Semantic state | `schema_version: "9.0"` | Artifacts, snapshots, commitments, materializations |
| Reader Discovery | `kristal.discovery/1.0` | **Noncanonical** discovery declaration |
| Reader Inventory | `kristal.reader-inventory/1.0` | Recorded files and fingerprints |
| Reader Profile | `kristal.reader-profile/1.0` | Reader guidance, not permissions |
| Local Manager | `kristal.manager-local-inventory/0.1-candidate` | Candidate operational export |
| Manager alpha.14 | `kristal.manager-operational-assessment/0.2-candidate` | Local diagnosis, not a certificate |
| Konstellation relation registry | Repository JSON Schema contract, version 0.2 | Domain limited to 10 types per definition |
| NavigationPlan / projections | Repository 1.0 contracts | **Derived** rendering plans and projections |

## Separate v11 preview (October 27 snapshot)

| Component | Pin / version | Scope |
| --- | --- | --- |
| Framework v11 | `11.0.0-draft.4` | Exact-pinned external source for the optional local v11 view, **not** a supersession of the v10 reader's contract |
| Kristal Integration Pack | `0.3.0-alpha.1` | External local Python integration, verified against a script SHA and a Framework pin manifest |
| v11 reader configuration | `konstellation.v11-local-reader/0.1` | Explicit local dataset and principal allowlist; no per-assertion ACL |
| v11 derived view | `kristal.integration.read-view/v11.0-draft.1` | Derived and noncanonical KQ/KP/KA/KS references with lexical coverage statuses |

**Do not conflate** Framework v10's v9 semantic-state compatibility with Framework v11's separate pinned integration. The v11 preview does not run through the legacy QuerySpec/Reader Policy/NavigationPlan engine. See [[Framework v11 local reader|Local-V11-Reader]].

## Critical distinctions

```text
File SHA-256 ≠ State Commitment
Git commit ≠ State Commitment
Fresh Discovery ≠ certified canonical integrity
Manager export ≠ permission to read
Build ≠ C1 qualification
Synchronization ≠ immutable publication ≠ activation
Read projection ≠ Kristal canon
```

The Framework defines conformance contracts; a reader **does not replace** its verifiers. Manager can coordinate local diagnostics; it does not become an epistemic authority.

## Sources of truth

Exact definitions are found in Konstellation's `contracts/*.schema.json` and the Framework's `contracts/`, `spec/v9/`, `spec/v10/`, and `profiles/reader-discovery/`. This wiki reports what was **observed in the snapshots** and changes no contracts.

See [[Ecosystem and Responsibilities|Ecosystem-and-Responsibilities]] and [[Manager and Discovery|Manager-and-Discovery]].
