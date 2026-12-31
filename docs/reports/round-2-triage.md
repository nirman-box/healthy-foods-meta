# Round 2 triage — INIT-HF-001

## UI uplift

`prayog cr triage` with no behaviour flag returned Tier 0. The request is a layout and visual-system change. No CR file. The web pull request restyles the screens with shared tokens, cards, and a shell.

Delphi, two rounds, recorded here because Tier 0 writes no CR:

- Round 1: consumer screens need a food-delivery visual system: green brand, warm accent, cards, clear type, mobile-first spacing. Kitchen, delivery, and admin stay dense and operational.
- Round 2: keep empty, loading, and error text already required by the PRD. Meet WCAG AA contrast on brand green over white. Imagery placeholders stay text until photos exist.

## Demo gaps

| Gap | Triage | Route |
|---|---|---|
| Resume a paused plan | Tier 2, behaviour change | CR-01 |
| First signup becomes admin | Tier 2, replaces REQ-36 | CR-02 |
| No screen to add kitchen or delivery | Tier 0, bug against REQ-35 | web admin form |
| Kitchen and delivery lose the meal status | Tier 0, bug against REQ-08 and REQ-09 | API list keeps ready and delivered meals |
| Welcome shows a dash instead of the email | Tier 0, bug against REQ-34 | token carries email |
| Skip week shows 2020-W01 | Not reproduced. Live input is `2026-W01`. | no change |

## Test-run deviation

Ankit approved `task_verified_author: true` for this round. Harness pull requests: meta 8, design 9, api 18, web 14. Revert is the last step after merges.
