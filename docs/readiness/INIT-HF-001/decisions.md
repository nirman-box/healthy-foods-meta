---
contract-version: "3"
skill: resolve-decisions
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: nirman-box/healthy-foods-meta
role: product-manager
lane: pm
act: decide
actor: cursor-agent
actor-type: agent
model: grok-4.7
on-behalf-of: Cursor Agent
---

# Decisions — INIT-HF-001

- status: resolved
- cycle: 1
- checked-at: 2026-12-30T18:07:21Z

## Q1 — Smaller phase for the owner packet · round 1, 1 of 7

- question: Should INIT-HF-001 keep this 8-week phase as scoped, or move pause, skip, and custom diet profiles to a later phase, now that six owner choices wait in the decision packet?
- scenario: Candidate 1 is ready to hand over. Six choices were answered for the owner: outline Q38 and Delphi Q1 through Q5. The packet cap is 5 owner choices, so the packet opens with a scope-change. Pause, skip, and diet profiles are may-flex scope item SCP-05 and scope item SCP-06.
- example: Pause, skip, and custom diet profiles wait for a later phase. This phase keeps start, book, pay, deliver, count, kitchen marks, admin tracking, sign-in, drop-off, and admin meal create and remove.
- recommendation: B — The packet holds more owner choices than the cap, so a smaller phase is the packet's own signal. Pause, skip, and diet are the outline's may-flex items; cutting delivery would break a first-release must.
- rests-on: Decision packet cap is 5 owner choices [observed: prayog-skills/delivery-contract.yaml]; outline may-flex items are scope item SCP-05 and scope item SCP-06 [observed: docs/outline/INIT-HF-001.md]; first-release must includes scope item SCP-03 deliver a booked meal [observed: docs/outline/INIT-HF-001.md]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Keep this phase as scoped: scope item SCP-01 through scope item SCP-13 stay in, including pause, skip, and custom diet profiles | The candidate already covers the outline scope and the bring-ins | The owner still has six choices to resolve in one packet |
| **B** | Move pause, skip, and custom diet profiles (scope item SCP-05 and scope item SCP-06) to a later phase; keep the first-release musts and the bring-ins this job already uses | The packet sits on a smaller phase, matching the cap signal | Pause, skip, and diet were brought into this item on the outline |
| **C** | Cut delivery of a booked meal (scope item SCP-03) from this phase and keep booking and payment only | Removes the delivery path the kill counts | Scope item SCP-03 is a first-release must, and the objective is that a subscriber receives meals |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: A — Keep this phase as scoped: scope item SCP-01 through scope item SCP-13 stay in, including pause, skip, and custom diet profiles
- answered-by: owner
- round: 1
- applies-to: 1
- targets: R18
- from: outline Q38
- provisional: B — Move pause, skip, and custom diet profiles (scope item SCP-05 and scope item SCP-06) to a later phase; keep the first-release musts and the bring-ins this job already uses

## Q2 — Replacement kill after reshape · round 1, 2 of 7

- question: After readiness Q4 refuted the 30% undelivered kill on assumption ASM-03 and readiness Q5 chose no replacement, which kill line should INIT-HF-001 use?
- scenario: The outline kill was undelivered booked meals above 30% in 8 weeks. Readiness Q4 closed that assumption ASM-03 refuted. Readiness Q5 chose reshape. Delivery stays a first-release must as scope item SCP-03.
- example: Keep the chosen shape. Fail if 90% or fewer booked meals are delivered in 8 weeks from first release.
- recommendation: A — Readiness Q5 already refused cutting delivery and refused partner fulfilment; the replacement kill should use the same count as success.
- rests-on: readiness Q4 closed ASM-03 refuted [observed: docs/readiness/INIT-HF-001/questions.md]; readiness Q5 chose reshape [observed: docs/readiness/INIT-HF-001/questions.md]; success is more than 90% of booked meals delivered in 8 weeks [observed: docs/outline/INIT-HF-001.md ## success-measure]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Keep the chosen shape and delivery. Fail if 90% or fewer booked meals are delivered in the 8 weeks from first release. Wrong behaviour: booked meals stay booked or ready past their slot and are not delivered. | Kill matches the success count inverted, and delivery stays in the job | The 8 weeks of use have not happened; evidence stays none |
| **B** | Cut delivery from this phase and keep booking and payment only | Removes the delivery path the old kill named | SCP-03 is a first-release must, and the objective is that a subscriber receives meals |
| **C** | Switch to partner kitchens and riders without a subscriber place | A shape the outline already listed | Subscriber actions split, and partner riders can still leave meals undelivered |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A — Keep the subscriber-kitchen-delivery-admin shape and delivery in this phase. Replace the refuted kill: the shape fails if 90% or fewer booked meals are delivered in the 8 weeks from first release. Wrong behaviour: booked meals stay booked or ready past their slot and are not delivered. Evidence: none.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: C6
- from: outline Q38
- provisional: A — Keep the subscriber-kitchen-delivery-admin shape and delivery in this phase. Replace the refuted kill: the shape fails if 90% or fewer booked meals are delivered in the 8 weeks from first release. Wrong behaviour: booked meals stay booked or ready past their slot and are not delivered. Evidence: none.

## Q3 — Kill assumption ASM-03 · round 1, 3 of 7

- question: Should INIT-HF-001 keep assumption ASM-03, that 90% or fewer booked meals delivered in the 8 weeks from first release fails the shape?
- scenario: Delphi round 1 left assumption ASM-03 open for the product-manager. The panel gave benchmarks only. Mature meal-kit logistics sit near 99% successful delivery. This first release has evidence none.
- example: Keep assumption ASM-03 as the reshaped outline set it: the shape fails if 90% or fewer booked meals are delivered in the 8 weeks from first release.
- recommendation: A — The reshape already set this kill after readiness refuted the 30% line. Delphi may not close a kill assumption, so keeping the reshape line is the option that does not reopen that refutation.
- rests-on: Assumption ASM-03 is the kill assumption, evidence none [observed: docs/prd/INIT-HF-001/1.md]; outline Q38 replaced the refuted 30% undelivered line [observed: docs/outline/INIT-HF-001.md]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Keep assumption ASM-03: fail if 90% or fewer booked meals are delivered in the 8 weeks from first release | Matches the reshaped outline kill and the success count inverted | Evidence is none; 90% is looser than mature meal-kit logistics |
| **B** | Tighten assumption ASM-03 to fail below 95% delivered in those 8 weeks | Closer to small-food-business last-mile floors | A first-release kitchen may trip a 95% line on a few misses |
| **C** | Drop assumption ASM-03 and keep only the success measure | No separate kill | Readiness already required a replacement kill after the 30% line was refuted |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A — Keep assumption ASM-03: fail if 90% or fewer booked meals are delivered in the 8 weeks from first release
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-03
- from: delphi-questions Q1
- provisional: A — Keep assumption ASM-03: fail if 90% or fewer booked meals are delivered in the 8 weeks from first release

## Q4 — Kill line PDC-44 · round 1, 4 of 7

- question: Should INIT-HF-001 keep decision PDC-44, the kill line that fails if 90% or fewer booked meals are delivered in the 8 weeks from first release?
- scenario: Delphi round 1 left decision PDC-44 open for the product-manager. The panel benchmarked mature logistics near 99% and left the line to the product-manager.
- example: Keep decision PDC-44: fail if 90% or fewer booked meals are delivered in the 8 weeks from first release. Wrong behaviour: booked meals stay booked or ready past their slot and are not delivered.
- recommendation: A — Outline Q38 already set this kill to match success inverted. Tightening or loosening now would reopen a line set on reshape.
- rests-on: Outline Q38 set the kill as 90% or fewer delivered in 8 weeks [observed: docs/outline/INIT-HF-001.md]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Keep decision PDC-44 as the reshaped outline set it | Same count as success inverted; already decided on reshape | 90% is looser than mature meal-kit logistics |
| **B** | Tighten decision PDC-44 to fail below 95% delivered | Closer to small-business last-mile floors | A first release may trip 95% on a few misses |
| **C** | Loosen decision PDC-44 to fail below 80% delivered | More room for first-release misses | A weak kill can pass while success fails |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A — Keep decision PDC-44 as the reshaped outline set it
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-44
- from: delphi-questions Q2
- provisional: A — Keep decision PDC-44 as the reshaped outline set it

## Q5 — Success threshold PDC-04 · round 1, 5 of 7

- question: Should INIT-HF-001 keep decision PDC-04: more than 90% of booked meals delivered in the 8 weeks from first release?
- scenario: Delphi round 1 left decision PDC-04 open for the product-manager. The counted thing matches meal-subscription handover. The 90% figure is this item's own line.
- example: Keep decision PDC-04: more than 90% of booked meals delivered in the 8 weeks from first release. Count lands in the meal booking record.
- recommendation: A — The product-manager already set more than 90% on the outline. Changing it now would split success from the kill line Delphi is asking to keep.
- rests-on: Outline success is more than 90% of booked meals delivered in 8 weeks [observed: docs/outline/INIT-HF-001.md]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Keep decision PDC-04: more than 90% of booked meals delivered in 8 weeks | Matches the outline success measure the product-manager already set | 90% is a weak bar next to mature meal-kit logistics |
| **B** | Raise decision PDC-04 to more than 95% delivered | Closer to published last-mile floors | A first release may miss 95% while still delivering most meals |
| **C** | Lower decision PDC-04 to more than 80% delivered | Easier first-release bar | Success would sit below the kill line already set |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A — Keep decision PDC-04: more than 90% of booked meals delivered in 8 weeks
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-04
- from: delphi-questions Q3
- provisional: A — Keep decision PDC-04: more than 90% of booked meals delivered in 8 weeks

## Q6 — Guardrail PDC-05 · round 1, 6 of 7

- question: Should INIT-HF-001 keep decision PDC-05: cancelled booked meals stay under 10% of booked meals in the 8 weeks from first release?
- scenario: Delphi round 1 left decision PDC-05 open for the product-manager. Meal plans publish skip and cancel cutoffs. None uses this 10% cancelled-meal guardrail.
- example: Keep decision PDC-05: cancelled booked meals stay under 10% of booked meals in the 8 weeks from first release.
- recommendation: A — The product-manager already set cancelled booked meals under 10%. Dropping the guardrail would leave success without the line the outline requires.
- rests-on: Outline guardrail is cancelled booked meals under 10% in 8 weeks [observed: docs/outline/INIT-HF-001.md]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Keep decision PDC-05: cancelled booked meals stay under 10% in those 8 weeks | Matches the outline guardrail the product-manager already set | 10% is this item's own line, not a published cancel rate |
| **B** | Tighten decision PDC-05 to cancelled booked meals under 5% | Stricter cancel control | Pause, skip, and a 24-hour cancel timeline may push cancels above 5% |
| **C** | Drop decision PDC-05 | One less count | The outline requires a guardrail beside success |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A — Keep decision PDC-05: cancelled booked meals stay under 10% in those 8 weeks
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-05
- from: delphi-questions Q4
- provisional: A — Keep decision PDC-05: cancelled booked meals stay under 10% in those 8 weeks

## Q7 — Count rules for booked versus delivered · round 1, 7 of 7

- question: For INIT-HF-001, which meals sit in the booked denominator, and when does a handover count as delivered?
- scenario: All three Delphi experts asked whether cancelled meals stay in the booked count, whether a late handover still counts as delivered, and whether meals whose slot has not passed are in the 8-week rate. Spec would otherwise guess.
- example: Booked count includes every meal booked for a slot in the window, including later cancelled meals. Delivered means marked delivered, including after the slot. Meals whose slot has not passed stay out of the rate until the slot passes. Cancelled meals also count on the guardrail.
- recommendation: A — The meal booking record keeps cancelled rows, and a late handover still means the subscriber received the meal. Leaving future slots out until they pass stops an unfinished week from looking like a miss.
- rests-on: Meal booking records are not deleted [observed: docs/prd/INIT-HF-001/1.md]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Booked count includes every meal booked for a slot in the window, including later cancelled meals. Delivered means the delivery person marked delivered, including after the slot. Meals whose slot has not passed are out of the rate until the slot passes. Cancelled meals also count on the guardrail | Spec can compute the rate from kept rows; a late handover still counts as received | Cancelled meals pull the delivered rate down even when remaining meals arrive |
| **B** | Booked count excludes cancelled meals. Delivered means marked delivered by the slot. Future slots stay out until they pass | Kill tracks handover of meals still due | A high cancel rate could hide missed deliveries |
| **C** | Booked count includes every booked meal. Only on-slot handovers count as delivered. Future slots stay in the rate | Strict slot discipline | A late but completed handover would count as a miss |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A — Booked count includes every meal booked for a slot in the window, including later cancelled meals. Delivered means the delivery person marked delivered, including after the slot. Meals whose slot has not passed are out of the rate until the slot passes. Cancelled meals also count on the guardrail
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-04
- from: delphi-questions Q5
- provisional: A — Booked count includes every meal booked for a slot in the window, including later cancelled meals. Delivered means the delivery person marked delivered, including after the slot. Meals whose slot has not passed are out of the rate until the slot passes. Cancelled meals also count on the guardrail

## Q8 — Guardrail fit · round 1, 8 of 8

- question: Does decision PDC-05, cancelled booked meals under 10%, measure the harm this shape can cause?
- scenario: The promoted PRD's guardrail counts cancelled booked meals. The harm this shape can cause is a booked meal that stays booked or ready past its slot and is not delivered. The review asks whether the guardrail catches that harm.
- example: Keep decision PDC-05. Cancelled booked meals stay under 10%. Undelivered booked meals stay on the kill and success lines.
- recommendation: A — The harm of a meal not handed over is already the kill and the success measure. The guardrail's job is the separate cancel harm the outline named.
- rests-on: Outline guardrail is cancelled booked meals under 10% [observed: docs/outline/INIT-HF-001.md]; kill and success count booked versus delivered [observed: docs/prd/INIT-HF-001.md]
- options:

| option | text | pros | cons | edit |
|---|---|---|---|---|
| **A** | Keep decision PDC-05 as the cancel guardrail. The kill and success lines already measure undelivered booked meals; the guardrail measures cancel harm beside them | Cancel harm and undelivered harm stay separate counts | A high cancel rate can still leave most remaining meals delivered | none |
| **B** | Replace decision PDC-05 with a guardrail on undelivered booked meals | The guardrail would repeat the kill count | The outline already set cancelled booked meals under 10% | change PDC-05 |
| **C** | Drop decision PDC-05 | One less count | The outline requires a guardrail beside success | remove PDC-05 |

- raiser: resolve-decisions
- blocks: true
- kind: success
- answer: A — Keep decision PDC-05 as the cancel guardrail. The kill and success lines already measure undelivered booked meals; the guardrail measures cancel harm beside them
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-05
- from: review guardrail-fit success

## Q9 — Which candidate to promote · round 1, 9 of 9

- question: Which candidate for work item INIT-HF-001 do you promote?
- scenario: Readiness handed candidate 1 over, and candidate 2 is the red team's no-rival record, so there is one candidate. The evaluation recommends candidate 1. Only the product-manager's answer promotes.
- example: Promote candidate 1. It is the only candidate readiness handed over, and it meets the outline objective.
- recommendation: A — Candidate 1 is the only candidate, readiness handed it over, and it meets the outline objective. Candidate 2 is a no-rival record, so there is no other candidate to promote.
- rests-on: Candidate 1 is handover yes [observed: docs/readiness/INIT-HF-001/report.md]; candidate 2 is a no-rival record [observed: docs/prd/INIT-HF-001/2.md]; candidate 1 carries the outline objective, including objective line OBJ-01, objective line OBJ-02, and objective line OBJ-03 [observed: docs/prd/INIT-HF-001/1.md]; the evaluation recommends candidate 1 [observed: docs/readiness/INIT-HF-001/evaluation.md]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Promote candidate 1: the subscriber-kitchen-delivery-admin shape that meets the outline objective | Candidate 1 is handover yes, meets the must-hold lines and first-release must items, and is the only candidate | Assumption ASM-03 stays a release bet with evidence none |
| **B** | Do not promote candidate 1; send it back for revision | Another author pass can change the candidate before a live PRD exists | Readiness already handed candidate 1 over, and there is no rival shape to promote instead |

- raiser: product-manager
- blocks: true
- kind: promote
- answer: A — Promote candidate 1: the subscriber-kitchen-delivery-admin shape that meets the outline objective
- answered-by: owner
- round: 1
- applies-to: 1
- targets: E1
- from: readiness-questions Q23
- provisional: A — Promote candidate 1: the subscriber-kitchen-delivery-admin shape that meets the outline objective

## Q10 — Promote con on assumption ASM-03 · round 1, 10 of 10

- question: Choosing to promote candidate 1 accepts that assumption ASM-03 stays a release bet with evidence none. Should that con stay on the promoted PRD?
- scenario: Promote question Q23 option A named this con. The promoted PRD already records assumption ASM-03 as accepted-risk until release. The review asks the owner to own that con.
- example: Keep assumption ASM-03 as accepted-risk until release.
- recommendation: A — The promoted PRD already names assumption ASM-03 as accepted-risk with the release signal. Owning the promote con does not change the paper.
- rests-on: Assumption ASM-03 status accepted-risk [observed: docs/prd/INIT-HF-001.md]; promote option A named the release bet [observed: docs/readiness/INIT-HF-001/questions.md]
- options:

| option | text | pros | cons | edit |
|---|---|---|---|---|
| **A** | Keep assumption ASM-03 as accepted-risk until release. The meal booking record shows it false if 90% or fewer booked meals are delivered in 8 weeks | The promoted PRD already carries this accepted risk | The 8 weeks of use have not happened | none |
| **B** | Reopen assumption ASM-03 and send the promoted PRD back | Another pass can change the kill | Readiness already accepted the bet | back into the cycle |

- raiser: resolve-decisions
- blocks: true
- kind: success
- answer: A — Keep assumption ASM-03 as accepted-risk until release. The meal booking record shows it false if 90% or fewer booked meals are delivered in 8 weeks
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-03
- from: review unowned-con Q23-A
- asked-to: product-manager
