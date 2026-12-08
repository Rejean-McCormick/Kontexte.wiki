# Scenario Catalogue — 60 Neutral Frames

## Export readiness is separate from catalogue membership

The snapshot contains 17 mission files / 92 steps. The P1 exporter accepted only the seven designs with the explicit private/no-real-spending/no-real-tax guarantees (63 steps); ten historical missions (29 steps) were denied. This observed result concerns export readiness, not pedagogical quality or authorization. See [Tandem Teacher Preview Export](Tandem-Teacher-Preview-Export) for the per-mission matrix.

Kontexte v0.2 contains **60 culturally neutral scenario seeds** in `data/trames/catalogue-neutral-v0.2.json`. The source is a French-Canadian JSON record with the format identifier `kontexte.catalogue-trames/1` and status `idees_de_scenarios_non_executables` — literally, **non-executable scenario ideas**.

## Why minimal frames?

An activity should begin with the **problem structure**, not finished prose or illustrations. A frame captures the smallest reusable logic from which different settings, grades, role skins, and participation patterns can be derived.

Example source frame (translated for this Wiki):

| Field | Example: shared celebration |
| --- | --- |
| Scenario ID | `fete-commune` |
| Trigger | A shared celebration is announced |
| Tension | Several teams depend on each other's preparations |
| Information to combine | Needs + available resources |
| Typical actions | Make, invite, organize, deliver |
| Expected outcome | An event and shared productions |
| Possible follow-up | A required material is missing |
| Suggested scope | Whole school, potentially kindergarten through Grade 6 |

The original frame also lists optional roles, possible subject domains, and variation axes. **Its roles are suggestions, not mandatory identities.**

## Ten families

1. **Events** — organize celebrations, performances or markets.
2. **Making and repair** — design, build or fix objects.
3. **Investigations** — combine clues or incomplete messages.
4. **Mutual aid** — support other participants and welcome newcomers.
5. **Environment** — gardens, living things, water and shared resources.
6. **Economy** — budgets, fictional money, allocations and tradeoffs.
7. **Communication** — invitations, news, translation and explanations.
8. **Science** — observations, fair comparisons and measurement.
9. **Movement and orientation** — routes, deliveries and spatial reasoning.
10. **Collective life** — decisions, responsibilities, rules and privacy.

These names describe the catalogue's intended grouping, not a new hard-coded enum in the Python runtime.

## Design checklist

A strong frame answers: *What changed? Who needs to act? What information is missing or split? Why is action difficult but possible? What artifact or observable change will result? What new tension could be released when the group succeeds?*

Do **not** attach specific laws, religions, foods, dates, languages or curricular competency codes to the neutral problem if those belong to a localized variant. Prefer a culturally reviewable overlay for that information.

## From a frame to an experience

1. Keep the `id` and central problem invariant.
2. Apply a cultural/educational overlay keyed by `base_trame_id`.
3. Choose accessible, optionally themed role perspectives.
4. Prepare steps, resources, clue fragments and alternate supports.
5. Have Orgo coordinate actual tasks and approved information release.
6. Have Ekole collect and validate educational evidence.

The existing v0.3 overlay is **data and documentation**; a generalized runtime resolver and full Orgo compiler remain planned. See [Cultural Localization](Cultural-Localization) and [Roadmap and Limitations](Roadmap-and-Limitations).

## Référence propriétaire — snapshot du 7 décembre 2026

Technical mapping candidates; no automatic learning evidence.

### Revue pédagogique — lot 2

Le catalogue des 202 Kristals est **interne et expérimental**, pas un équivalent certifié du Programme de formation de l'école québécoise.

La banque possède maintenant **55 correspondances candidates vérifiées techniquement**, entre 7 missions et des Kristals existants. Elles ne changent pas `steps[].curriculum_ids`, donc Ékole ne reçoit aucune nouvelle preuve d'apprentissage automatiquement.

- Consulter `integrations/ekole/REVUE_PEDAGOGIQUE_55_CANDIDATS.csv` pour décider, étape par étape, si la proposition convient; fournir un critère observable par discipline.
- Le registre JSON contient le hash SHA-256 de la consigne et la version de mission; toute retouche à une consigne invalide le registre jusqu'à régénération et nouvelle revue.
- L'approbation future doit être versionnée et liée à un enseignant habilité; elle ne doit pas être inférée d'un test automatique.
- Les 10 missions historiques sans `safety.real_spending:false`, `safety.real_taxes:false`, `safety.publication_default:private` sont dans `integrations/ekole/securite-missions-historiques-a-revoir.json`. Leur aperçu Tandem reste bloqué. Réviser séparément la sécurité de chacune avant de changer les propriétés.

Vérification : `python -m kontexte.curriculum_candidates --json` avec `PYTHONPATH=src`.

Source du dépôt : `docs/banque-worlds/REVUE_PEDAGOGIQUE_ET_SECURITE_LOT2.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
