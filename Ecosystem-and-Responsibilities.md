# Ecosystem and Responsibilities

| Component | Responsible for | Must not claim to do |
| --- | --- | --- |
| **Kristal Framework v10** | Standards, contracts, commitments, hosting profiles | Grant publication permissions to a specific instance |
| **Kristal Authoring Kit** | Local builds, derivations, Discovery, authoring checks | Act as an independent qualifier |
| **Arketype** | `ARK-xx` structure catalog, `PRF-xx` usage profiles, presentation conventions | Certify content, access the canon, or infer authority from a name |
| **Kristal Manager** | Inventory and operational checks; future strictly authorized synchronization | Replace C1/C2/C3 or grant access merely because an entry is inventoried |
| **KristalDiag / C1** | Independent qualification of a candidate | Authorize publication beyond its mandate |
| **Bootstrap / C2** | Policy and authorization decisions | Change a Kristal's logical content |
| **Hosting / C3** | Publication and host-related checks | Replace C1/C2 with the mere existence of a GitHub repository |
| **Konstellation** | Reading, selection, navigation, queries, projection, visualization | Mutate canon, assert truth, or publish |
| **Interaction Kernel** | Typed exchanges, envelopes, references, interaction profiles | Become a domain-specific Kristal reader |
| **Daat** | Controlled mappings and bridges between IK systems/profiles | Require changes merely to enable local reading |

## Target release and read owner interfaces

> Source: `docs/FINAL_SYSTEM_BRANCH03.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Repository responsibility and target handoff

**Sole responsibility:** adaptive navigation and authorized derived read interfaces. Neither a semantic authority nor publication/activation service.

**Current implementation evidence:** the full reader contains v6 normalized-pack, local v9/v10 and isolated optional Framework v11 preview paths. `server/integrations/manager-adapter.mjs` accepts a bounded manager inventory with separate access policy; the `/v11` preview requires independently pinned Framework and Integration Pack copies.

**Target interfaces:** authorizes read scopes independently for each reader profile, imports approved release/surface digests and displays semantic IDs and locale fallback without rewriting owner data. Konstellation Light is a separate, more constrained static reader.

**Acceptance:** explicit selected Kristal, no arbitrary private workspace scans, correct principal/policy filtering, stale and invalid read views denied, stable provenance across locales, independent offline/online reader behavior.

**Snapshot constraints:** this archive has no `package-lock.json` and no installed `ajv`/other npm dependencies; Node 22 here is below the documented >=24.15 target, so only dependency-free targeted tests were executable. Do not create a fictitious lockfile to bypass Publisher safety.

### Cross-repository owner work still pending

- Agree exact qualified Framework/Kit/release profile and visibility classification, including v11 read-projection compatibility where adopted.
- Define producer and consumer revision pins and run the same accepted/denied fixtures at both endpoints before calling a boundary qualified.
- Keep public Git and Pages writes blocked until legitimate owners independently approve exact data/audience, proof issuers are verified, and rollback has real deployment evidence.
- The cross-repository synthetic C3→Light test lives in the branch-level integration bundle; it proves integrity and format compatibility for one fixture **only**, not real publication or full reader compatibility.

## Arketype: structure is not truth

Arketype is a **nonnormative design library**. Its archetypes, usage patterns, and profiles can help Konstellation choose a view **when the mapping to the instance is explicit and attributable**. A parser, renderer, or Arketype suggestion is neither executable code that should be loaded automatically nor an epistemic validation.

## Interaction Kernel and Daat

The snapshot used for this integration retains existing IK interoperability and compatibility locks. No IK or Daat protocol change was shown to be necessary for opening a local Kristal in Konstellation. Evolving IK would require profile negotiation and a dedicated conformance suite.

## Separation of duties

```text
Define logical truth: Kristal + Framework
Build: Authoring Kit
Qualify: C1
Authorize: C2
Host/publish: C3, subject to the required evidence
Inventory/observe: Manager
Explore: Konstellation
Transport interactions: Interaction Kernel / Daat
```

References: Framework `docs/28_V10_ECOSYSTEM_ALIGNMENT.md`, Arketype `arketype/docs/ECOSYSTEM_ALIGNMENT.md`, and Konstellation `docs/33-kristal-v10-local-reader.md`.
