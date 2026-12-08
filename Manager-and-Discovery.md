# Kristal Manager and Reader Discovery

## Why Manager and Konstellation are separate

**Manager** observes the Kristal fleet: presence, structure, inventory, Discovery metadata, and—on request—state commitments verified by the Framework reference tool. **Konstellation** consumes only authorized information and verifies the files it opens. Manager does not render the graph; Konstellation neither publishes nor qualifies the canon.

## Chain of checks

```text
Authoring Kit → builds artifacts / regenerates Discovery
Framework    → defines schemas and verifies commitments
Manager      → produces a local operational assessment
Operator     → defines exposure/read permissions
Konstellation→ shows filtered diagnosis and opens through its reader
```

## Interpreting statuses

| Status | What it establishes |
| --- | --- |
| `LOCAL_STRUCTURE_ONLY` | Local structure exists; full integrity has not been established |
| `ATTENTION_REQUIRED` | An operational issue or metadata requiring a refresh needs attention |
| `LOCAL_CHECKS_PASSED` | The local checks **actually performed** did not fail |
| `BLOCKED` | Policy or local checks blocked the operation |
| `stale` (Discovery) | Derived inventory no longer matches recorded files |
| `consistent_unverified` (Discovery) | Declarations agree, **but files were not verified** |
| `VERIFIED` (Framework state) | Referenced state check is reported as successful, within the scope that must be examined |

None of these statuses alone establishes C1/C2/C3, publication, activation, or access rights. A status can be missing, unevaluated, or outdated.

## Optional Manager export integration

The `My Kristals` prototype can consume a local Manager export under a **separate private access policy**. The server filters authorized entries first; the interface must not expose hidden objects' paths, internal errors, private fingerprints, or statistics.

Illustrative example from Manager alpha.14:

```powershell
python -m kristal_manager export C:\mycode\Kristal\locals --verify-sources --output C:\private\manager-inventory.json
```

The operator must create the access policy based on `examples/fleet/manager-access-policy.example.json`, using exact identities. **Do not use the synthetic example unchanged.** See `docs/32-manager-discovery-3.3.md` and `docs/33-kristal-v10-local-reader.md` for full configuration. Do not enable the Manager export if your only goal is the neutral selector: it works independently.

## Fixing a `stale` inventory

Regeneration belongs to the **Authoring Kit**, not Manager or Konstellation. Run `build-discovery` again, validate recorded files, and recheck with Manager/Framework. An outdated inventory does not automatically invalidate the canon's State Commitment.

See [[Security|Security-and-Privacy]] and [[Contracts and Versions|Contracts-and-Versions]].

## Référence propriétaire — snapshot du 7 décembre 2026

Manager discovery profile; no implicit public publication.

### Konstellation — Manager inventory and Authoring Kit 3.3 Discovery

**Status:** working-tree, read-only, local-only integration. The Manager producer contract is a **candidate**, not a ratified inter-project contract. Discovery metadata is **noncanonical and advisory**. No sync, mutation, publication, qualification or activation is added. This changes only Konstellation's local consumer.

### 3. Build a minimal Discovery catalog

You can supply **explicit** Authoring Kit 3.3 manifests, never an auto-discovered directory:

```powershell
node scripts/project-discovery.mjs --output C:\private\discovery-catalog.json C:\Kristals\VehiculeDiag\kristal.discovery.json
```

The script reads only the named discovery file plus its adjacent `derived/reader-profile.json` when present; it checks format, status and shared `source_fingerprint`. The output only carries `state_ref`, declared classification (`ARK-xx` / `PRF-xx`), organization, suggested reader, optional access pattern, measured registered bytes and the source fingerprint for lineage. The source fingerprint is **not** a v9 logical commitment and cannot authorize access. An operator must ensure metadata is suitable for disclosure before configuring it. Missing classifications use the generic reader; no classification is inferred. No parser configuration is executed automatically, and no local filesystem path or source payload is returned to the browser.

**Important limit:** the catalog's source fingerprint is a *declared link*, not proof that its measured source files are still identical. For a trustworthy runtime reader, separately verify actual artefacts and freshness using the Authoring Kit. This consumer never promotes advisory metadata to semantic state.

Source du dépôt : `docs/32-manager-discovery-3.3.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
