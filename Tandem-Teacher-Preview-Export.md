# Tandem Teacher Preview Export

Kontexte owns the pedagogical design. Its local P1 exporter produces `ekole.tandem-teacher-preview/1.0`, not an operational Orgo Task or permission. The contract is deliberately narrower than the scenario catalogue.

## Export contract

The source must be `kontexte.mission/1` with `synthetic: true`. Safety must explicitly declare `real_spending: false`, `real_taxes: false` and `publication_default: private`. Role and step references are unique; the dependency order must refer only to earlier steps. There are 1–50 roles and 1–50 steps. Explicit nonzero canonical tenant, World and release UUIDs plus a workflow reference are design labels only. Each output task has exactly `task_ref`, `role_code`, `state`, `fragment_refs`. The initial state is `ready` without predecessors, otherwise `waiting`; the exporter always emits empty fragment references. No names, grades, photos, payments or hidden clues are carried.

```bash
PYTHONPATH=src python -m kontexte ekole-tandem-preview fete-sorciere \
  --tenant-id 11111111-1111-4111-8111-111111111111 \
  --world-id 22222222-2222-4222-8222-222222222222 \
  --world-release-id 33333333-3333-4333-8333-333333333333 \
  --workflow-ref fete-sorciere-v1 --out preview.json
```

The example UUIDs are fictional. Kompose validates the closed shape and compares the initial design against the source; Ékole validates the display shape; Akor reuses both owner modules before producing a review intent.

## Observed compatibility — supplied snapshots, 2026-12-08

| Scenario | Steps | Local P1 → P3 request → Orgo review* |
|---|---:|---|
| `atelier-mecanique` | 3 | Denied at export: explicit safety guarantees missing |
| `boulangerie` | 3 | Denied at export: explicit safety guarantees missing |
| `chantier-maquette` | 3 | Denied at export: explicit safety guarantees missing |
| `conseil-village` | 3 | Denied at export: explicit safety guarantees missing |
| `expedition` | 3 | Denied at export: explicit safety guarantees missing |
| `fete-sorciere` | 11 | PASS |
| `grand-menage-chez-mamie` | 8 | PASS |
| `jardin-fermier` | 3 | Denied at export: explicit safety guarantees missing |
| `laboratoire` | 3 | Denied at export: explicit safety guarantees missing |
| `mystere-de-la-bibliotheque` | 8 | PASS |
| `pique-nique-des-saisons` | 8 | PASS |
| `rallye-des-metiers` | 8 | PASS |
| `randonnee-a-velo` | 10 | PASS |
| `salon-coiffure` | 3 | Denied at export: explicit safety guarantees missing |
| `sorciere-solo` | 2 | Denied at export: explicit safety guarantees missing |
| `spectacle-clown` | 3 | Denied at export: explicit safety guarantees missing |
| `spectacle-des-histoires` | 10 | PASS |

*The V11 offline harness used actual Kontexte, Kompose, Ékole, Akor and Orgo owner modules, but supplied a synthetic scope report in place of the unavailable Orgo_Worlds repository. Seven missions / 63 steps reached Orgo `REVIEW_ONLY`; ten missions / 29 steps were refused before P1 output. This is expected fail-closed behavior for designs without the explicit safety declarations, not a finding that their narrative content is invalid. Do not invent safety declarations to bypass the gate. A separate owner review is required.*

Kontexte's test directory passed 96 tests plus 51 subtests in Linux. No operational admission, actual World release, teacher approval, child publication, runtime workflow or remote service was exercised. A completed Task is not proof of learned competence.

**Sources:** `src/kontexte/tandem.py`, `data/missions/*.json`, `tests/test_tandem_ekole_handoff.py`; the receiving modules in Kompose, Ékole, Akor and Orgo. See [Orgo Integration](Orgo-Integration) and [Development and Testing](Development-and-Testing).
