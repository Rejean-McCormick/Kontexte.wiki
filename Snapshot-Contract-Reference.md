# Contract shapes in the snapshot

**Snapshot / référence : 2026-12-07.** Design and preview shapes, not Orgo runtime authorization.

Static extract of checked-in descriptors, not a validator. Nested constraints, references, composed schemas and native behavior must be checked in the original files.

[Related reference](Architecture) · [Home](Home)

## `schemas/qc3-b5-plan-enseignant.schema.json`

SHA-256: `e15a0d11b85dee32543e356cc35009bb552429287d44c8b7fbcfab8d245e5373`

- `$id`: `"https://example.invalid/kontexte/qc3-b5-plan-enseignant.schema.json"`
- `title`: `"Kontexte B5 — Plan de préparation réservé à l'enseignant"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `format` | yes | const="kontexte.b5-plan-enseignant/1" |
| `id` | yes | type="string" |
| `audience` | yes | const="teacher_only" |
| `statut` | yes | const="prototype_a_valider_humainement" |
| `titre` | yes | type="string" |
| `source_origine` | yes | type="object" |
| `niveau` | yes | const="primaire-3" |
| `semaine_indicative` | yes | const=10 |
| `roles_suggeres` | yes | type="array"; minItems=1 |
| `objectifs_candidats` | yes | type="array"; minItems=1 |
| `kristals_candidats` | yes | type="object" |
| `scenario_complet_source` | yes | type="object" |
| `etapes_suggerees` | yes | type="array"; minItems=1 |
| `preuves_proposees` | yes | type="array" |
| `restrictions` | yes | type="array" |
| `provenance` | yes | type="object" |

## `schemas/qc3-b5-preview-eleve.schema.json`

SHA-256: `a435e804e7f7972a2ab7c5c630bf621c817d81e5286c3b1457a644dc1ac59f0a`

- `$id`: `"https://example.invalid/kontexte/qc3-b5-preview-eleve.schema.json"`
- `title`: `"Kontexte B5 — Aperçu élève fictif non publié"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `format` | yes | const="kontexte.b5-preview-eleve/1" |
| `id` | yes | type="string" |
| `audience` | yes | const="student_preview" |
| `statut` | yes | const="prototype_pour_relecture_non_publie" |
| `titre` | yes | type="string" |
| `niveau` | yes | const="primaire-3" |
| `intro` | yes | type="string" |
| `tache` | yes | type="string" |
| `mode_solo_sans_fragments` | yes | type="object"; additionalProperties=false |
| `mission_collective` | yes | type="object"; additionalProperties=false |
| `roles` | yes | type="array"; items: type="object" |
| `objectifs_candidats` | yes | type="array"; items: type="object" |
| `provenance` | yes | type="object" |

## `schemas/mission.v1.schema.json`

SHA-256: `59c3abc671fa959dbca3929a4a70978deed2bc325901b9e4baeb4108a7aa6222`

- `$id`: `"https://example.invalid/kontexte/mission.v1.schema.json"`
- `title`: `"Kontexte Mission v1"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `format` | yes | const="kontexte.mission/1" |
| `id` | yes | type="string"; pattern="^[a-z][a-z0-9_-]{1,80}$" |
| `version` | yes | type="string"; minLength=1 |
| `synthetic` | yes | const=true |
| `title` | yes | type="object"; additionalProperties=false |
| `fiction` | yes | type="object"; additionalProperties=false |
| `year_suggestion` | yes | type="integer"; minimum=1; maximum=6 |
| `roles` | yes | type="array"; uniqueItems=true; items: type="string" |
| `fragments` | yes | type="array"; items: type="object" |
| `steps` | yes | type="array"; minItems=1; maxItems=60; items: type="object" |
| `joins` | yes | type="array"; items: type="object" |
| `adaptation` | yes | type="object"; additionalProperties=false |
| `status` | no | type="string" |
| `safety` | no | type="object" |
| `constraints` | no | type="object" |

## `schemas/role.v1.schema.json`

SHA-256: `b33c124446257d0c1b2cf667e5f07c6cdaab324c12de17ad191918c56cfe04c1`

- `$id`: `"https://example.invalid/kontexte/role.v1.schema.json"`
- `title`: `"Kontexte Role v1"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `format` | yes | const="kontexte.role/1" |
| `id` | yes | type="string"; pattern="^[a-z][a-z0-9_-]{1,80}$" |
| `name` | yes | type="object"; additionalProperties=false |
| `intro` | yes | type="object"; additionalProperties=false |
| `theme` | yes | enum=["sorciere","boulanger","neutral","scene"] |
| `actions` | yes | type="array"; maxItems=100; items: type="string" |
| `objects` | yes | type="array"; maxItems=100; items: type="string" |
| `problems` | yes | type="array"; maxItems=100; items: type="string" |
| `partners` | yes | type="array"; maxItems=100; items: type="string" |
| `visual_id` | no | type="string"; pattern="^role-[a-z][a-z0-9_-]{1,80}$" |
