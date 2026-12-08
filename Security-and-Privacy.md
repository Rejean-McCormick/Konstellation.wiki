# Security, Privacy, and Authority Boundaries

## Private C1 access and reference integrity

The local profile uses loopback, explicit private configuration outside Git, a configured local principal, and disabled anonymous/public read-only access. Every admitted principal must already be authorized for **all** configured datasets: no fine-grained per-assertion ACL is attested. Do not expose this profile to a LAN or let an API accept arbitrary filesystem paths.

A crosswalk mapping is a declared reference, not a grant to read a second dataset, nor proof of equality between namespace-local IDs. Rebootstrap and check the destination in its own context. The older discovery mechanism and v11 preview remain distinct. A stale context is rejected; neither retry nor changing an identity label overrides policy. Source pin compatibility and a successful local preview do not authorize publication.

**Source basis (7 December snapshot):** `Konstellation/docs/ai/USAGE_C1.md`; `Konstellation/docs/DIK_FEDERATION_V02_BOUNDARY.md`; `Konstellation/server/index.mjs`. Source inspection only; no fresh test run.

## Primary rule

**A visible file or inventory entry is not automatically authorized for reading.** Manager supplies observations; Discovery profiles suggest reading paths; authorization and Reader Policy are separate.

## Neutral-selector protections

The local catalog checks for the `local` deployment profile, loopback interface, existing root directory, immediate subdirectories, bounded names, rejection of entry-level symbolic links, and a maximum of 500 entries. Selection uses a cataloged ID rather than a browser-provided file path. Local reading is not intended for `lan`, `shared`, or `public` deployments.

## Protections for read data

1. Validate the formats and actual paths consumed.
2. Verify sizes, fingerprints, and derived-model invariants when declared.
3. Apply Reader Policy before queries, facets, plans, explanations, and counts.
4. Do not expose private Manager inventory paths in the interface.
5. Do not load parser, component, or renderer code based on unverified Arketype or Discovery recommendations.
6. Never modify canonical data through the reading path.

## Stronger caveat for the isolated v11 preview

The optional Framework v11 view is read-only and pin-verified, but its derived format has **no per-assertion access labels**. Access is gated by local profile, `read` scope and the explicit principal allowlist; that access covers **the entire configured dataset**. It is unavailable under `lan`, `shared`, and `public`. Do not use it to present restricted source material to a principal allowed to see only some assertions. See [[Framework v11 Local Reader|Local-V11-Reader]].

## Hosting and synchronization

**Public synchronization may immediately expose the bytes transferred**, even without a qualified immutable publication. Local-reader integration triggers **no** GitHub push, activation, or C2 authorization. Any publication pipeline must independently establish its mandate, scope, and required C1/C2/C3 evidence.

## Practical advice

- Keep the server on `127.0.0.1` when browsing local Kristals.
- Protect private Manager configuration files and any tokens.
- Back up before replacing Konstellation or archiving legacy launchers.
- Never assume that a file hash proves the logical State Commitment.

References: `docs/19-security.md`, `docs/runbooks/THREAT-MODEL.md`, `server/integrations/local-catalog.mjs`, Framework `docs/16_SECURITY_AND_CONFIDENTIALITY.md`.
