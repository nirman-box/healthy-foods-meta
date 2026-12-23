---
contract-version: "3"
skill: triage-item
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: nirman-box/healthy-foods-meta
role: product-manager
lane: ops
act: triage
actor: cursor-agent
actor-type: agent
model: grok-4.7
on-behalf-of: Ankit Verma
---

# Questions — INIT-HF-001

## Q1 — Kind, attributes, id and intake repo · round 1, 1 of 1

- question: Which kind, attributes, work item id, and intake repo does this ask take?
- scenario: You asked in chat: "Creata a health food delivey app for subscribed healthy meals". No intake issue exists yet. The healthy-foods programme repos are scaffolds with login and health checks, and no meal, subscription, or delivery product. Triage records the kind, attributes, and id before any outline or PRD.
- example: Initiative, work item INIT-HF-001, no attributes: a new app that delivers subscribed healthy meals, intake issue on nirman-box/healthy-foods-meta.
- recommendation: A — The ask starts a new subscribed-meal delivery product, and the programme has no such product yet, so the initiative path and a meta-repo intake fit. Enhancement would record a live product the scaffolds do not contain, and security was not named in the ask.
- rests-on: the ask arrived as chat text with no intake issue [observed: this chat]; the programme has no prayog-board intake issues [observed: gh search issues prayog-board --owner nirman-box]; healthy-foods on develop is a Next.js BFF scaffold with login and a system status page [observed: nirman-box/healthy-foods README.md and develop tree]; healthy-foods-api on develop is a FastAPI foundation with health routes and empty business services [observed: nirman-box/healthy-foods-api develop tree]; the next free initiative id is INIT-HF-001 [observed: prayog ids propose --kind initiative]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | initiative, work item INIT-HF-001, no attributes; file the intake issue on nirman-box/healthy-foods-meta | first product of the programme; the outline and PRD can settle meals, subscriptions, and delivery; initiative context can travel with the intake | if this is an initiative, the five context parts (objective, actors, facts, policies, glossary) are still missing and will be asked next |
| **B** | initiative, work item INIT-HF-001, attribute security; file the intake issue on nirman-box/healthy-foods-meta | flags accounts, payments, and delivery addresses for later security work | the ask names no security concern, so the attribute would be inferred rather than given |
| **C** | enhancement, work item ENH-HF-001, no attributes; file the intake issue on nirman-box/healthy-foods | treats the existing healthy-foods web repo as the product to extend | the web and API repos are foundations with login and health only; subscribed meal delivery is a new product |

- raiser: product-manager
- blocks: true
- kind: triage
- answer: initiative, work item INIT-HF-001, no attributes; file the intake issue on nirman-box/healthy-foods-meta
- answered-by: owner
- round: 1
- applies-to: 1

## Q2 — Initiative context for INIT-HF-001 · round 1, 2 of 2

- question: Which context parts should work item INIT-HF-001 store with its intake?
- scenario: Q1 recorded this ask as an initiative. An initiative intake carries five context parts in your words: objective, actors, facts (each with its source), policies, and glossary. None of those parts were in the original chat ask. Triage names the missing parts now so you can add them before the intake is stored. A part still missing is stored as missing and warned; the item still goes on.
- example: Objective: subscribers receive healthy meals on a schedule. Actors: subscribers; kitchen staff; delivery riders. Facts: none yet. Policies: none yet. Glossary: subscription — a repeating meal plan a subscriber pays for.
- recommendation: A — No context text was given with the ask, and an initiative may go on with missing parts stored as missing. Waiting for a complete context would hold the first item of the programme on facts nobody has supplied yet.
- rests-on: Q1 recorded work item INIT-HF-001 as an initiative with no attributes [observed: Q1]; the original chat ask named no objective, actors, facts, policies, or glossary [observed: this chat]; an initiative intake uses those five context parts [observed: prayog-skills/delivery-contract.yaml artifacts.intake.context_parts]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Store work item INIT-HF-001 with objective, actors, facts, policies, and glossary all missing | triage can file the intake now; later outline and PRD questions can fill the gaps | later steps will mark context-gap warnings for facts the missing parts would have answered |
| **B** | I paste every context part I have in this reply; any part I leave out is stored missing | the intake keeps your words for the parts you know; missing parts stay honest | triage waits on this paste before filing the intake issue |
| **C** | Pause triage of work item INIT-HF-001 until I can bring all five context parts | the intake can be stored complete | the item stays unfiled until the context arrives |

- raiser: product-manager
- blocks: true
- kind: triage
- answer: Store work item INIT-HF-001 with objective, actors, facts, policies, and glossary all missing
- answered-by: owner
- round: 1
- applies-to: 1
