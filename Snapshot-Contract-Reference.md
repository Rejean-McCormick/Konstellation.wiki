# Contract shapes in the snapshot

**Snapshot / référence : 2026-12-07.** Reader/navigation contracts; not a grant to access a private Kristal or write source data.

Static extract of checked-in descriptors, not a validator. Nested constraints, references, composed schemas and native behavior must be checked in the original files.

[Related reference](Contracts-and-Versions) · [Home](Home)

## `contracts/query-spec.schema.json`

SHA-256: `d4e65aa5f7913613d5d49d22a6330400517cb7820be14ac8b8385f5b51c7e5bf`

- `$id`: `"urn:konstellation:schema:query-spec:0.2"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `schemaVersion` | yes | const="0.2" |
| `context` | yes | type="object"; additionalProperties=false |
| `selection` | yes | $ref="#/$defs/selection" |
| `order` | yes | const="entity_id_asc" |
| `pageSize` | yes | type="integer"; minimum=1; maximum=100 |

Named definitions: `term`, `filter`, `selection`, `link`.

## `contracts/result-set.schema.json`

SHA-256: `a592e5bee92fe7855a4fc54e69d6f21dab54962e07a1993c8be3835822247dd5`

- `$id`: `"urn:konstellation:schema:result-set:0.2"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `schemaVersion` | yes | const="0.2" |
| `context` | yes | type="object"; additionalProperties=false |
| `queryIdentity` | yes | type="string"; minLength=1 |
| `evaluation` | yes | const="complete" |
| `rows` | yes | type="array"; minItems=0; maxItems=100; items: type="object" |
| `assertions` | yes | type="array"; minItems=0; items: type="object" |
| `nextCursor` | yes | type=["string","null"] |
| `total` | yes | oneOf (see source) |

## `contracts/navigation-plan.schema.json`

SHA-256: `0fa47de8b446607a3b36d4cc7c467d21611a39e8e917553a95e57f845a442df2`

- `$id`: `"urn:konstellation:schema:navigation-plan:1.0"`
- `title`: `"Konstellation NavigationPlan v1.0"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `schemaVersion` | yes | const="1.0" |
| `mode` | yes | const="adaptive" |
| `derived` | yes | const=true |
| `semantics` | yes | const="navigation-affordances-not-kristal-authority" |
| `scope` | yes | type="object"; additionalProperties=false |
| `entityType` | yes | type="string"; minLength=1 |
| `entityTypeLabel` | yes | type="string" |
| `lensRef` | yes | type="string"; minLength=1 |
| `lensLabel` | yes | type="string" |
| `primaryRecipeId` | yes | $ref="#/$defs/recipeId" |
| `views` | yes | type="array"; minItems=1; maxItems=10; items: $ref="#/$defs/view" |
| `actions` | yes | type="array"; maxItems=8; items: type="object" |
| `profile` | yes | type="object"; additionalProperties=false |

Named definitions: `recipeId`, `rendererId`, `affordanceId`, `affordance`, `affordanceProfile`, `view`.

## `contracts/navigation-projection.schema.json`

SHA-256: `52e46aec1f521b0ea989b050f8f919698540258ee42db5804fa05496e077fcee`

- `$id`: `"urn:konstellation:schema:navigation-projection:1.0"`
- `title`: `"Konstellation Navigation Projection DTO v1.0"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `schemaVersion` | yes | const="1.0" |
| `projectionKind` | yes | enum=["timeline-lineage","tree","dag","flow","causal-feedback","matrix","state-flow","traceability","multiscale","spatial"] |
| `recipeId` | yes | type="string"; minLength=1 |
| `rendererId` | yes | type="string"; minLength=1 |
| `derived` | yes | const=true |
| `truncated` | yes | type="boolean" |
| `nextCursor` | yes | type=["string","null"] |
| `totalCandidates` | yes | type="integer"; minimum=0 |
| `explanation` | yes | $ref="#/$defs/explanation" |
| `items` | no | type="array"; items: $ref="#/$defs/timelineItem" |
| `links` | no | type="array"; items: $ref="#/$defs/timelineLink" |
| `nodes` | no | type="array"; items: $ref="#/$defs/node" |
| `edges` | no | type="array"; items: $ref="#/$defs/edge" |
| `roots` | no | $ref="#/$defs/idList" |
| `terminals` | no | $ref="#/$defs/idList" |
| `cycles` | no | type="array"; items: type="array" |
| `transitions` | no | type="array"; items: $ref="#/$defs/transition" |
| `starts` | no | $ref="#/$defs/idList" |
| `rows` | no | type="array"; items: $ref="#/$defs/node" |
| `columns` | no | type="array"; items: $ref="#/$defs/matrixColumn" |
| `cells` | no | type="array"; items: $ref="#/$defs/matrixCell" |
| `records` | no | type="array"; items: $ref="#/$defs/stateRecord" |
| `layers` | no | type="array"; items: $ref="#/$defs/layer" |
| `memberships` | no | type="array"; items: $ref="#/$defs/membership" |
| `crossLinks` | no | type="array"; items: $ref="#/$defs/edge" |
| `points` | no | type="array"; items: $ref="#/$defs/spatialPoint" |
| `places` | no | type="array"; items: $ref="#/$defs/spatialPlace" |
| `acyclic` | no | type="boolean" |
| `semantics` | no | type="string"; minLength=1 |
| `visualSemantics` | no | $ref="#/$defs/visualSemantics" |
| `attributeSemantics` | no | $ref="#/$defs/attributeSemantics" |
| `hierarchySemantics` | no | $ref="#/$defs/hierarchySemantics" |
| `visualAudit` | no | $ref="#/$defs/visualAudit" |

Root uses composed, referenced or conditional constraints; the table alone is insufficient.

Named definitions: `idList`, `node`, `explanation`, `edge`, `timelineItem`, `timelineLink`, `condition`, `transition`, `matrixColumn`, `matrixCell`, `stateRecord`, `layer`, `membership`, `spatialPoint`, `spatialPlace`, `coordinate`, `valuation`, `actionability`, `lineageSummary`, `visualSemantics`, `attributeSemantics`, `hierarchySemantics`, `visualAudit`.
