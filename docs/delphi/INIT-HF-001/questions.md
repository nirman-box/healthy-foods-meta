---
contract-version: "3"
skill: run-delphi
skill-version: 3.0.0-rc.10
kind: initiative
repo: nirman-box/healthy-foods-meta
role: product-manager
lane: pm
act: author
actor: cursor-agent
actor-type: agent
model: grok-4.7
on-behalf-of: Cursor Agent
---

# Questions — INIT-HF-001

## Q1 — Kill assumption ASM-03 · round 1, 1 of 5

- question: Should INIT-HF-001 keep assumption ASM-03, that 90% or fewer booked meals delivered in the 8 weeks from first release fails the shape?
- scenario: Delphi round 1 left assumption ASM-03 open-pm. The panel gave benchmarks only. Mature meal-kit logistics sit near 99% successful delivery. This first release has evidence none.
- example: Keep assumption ASM-03 as the reshaped outline set it: the shape fails if 90% or fewer booked meals are delivered in the 8 weeks from first release.
- recommendation: A — The reshape already set this kill after readiness refuted the 30% line. Delphi may not close a kill assumption, so keeping the PM's reshape line is the only option that does not reopen that refutation.
- rests-on: Assumption ASM-03 is the open kill assumption, evidence none [observed: docs/prd/INIT-HF-001/1.md]; outline Q38 replaced the refuted 30% undelivered line [observed: docs/outline/INIT-HF-001.md]; Delphi round 1 left assumption ASM-03 open-pm [observed: docs/delphi/INIT-HF-001/rounds/1/report.md]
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
- answered-by: acting
- round: 1
- applies-to: 1
- targets: ASM-03

## Q2 — Kill line PDC-44 · round 1, 2 of 5

- question: Should INIT-HF-001 keep decision PDC-44, the kill line that fails if 90% or fewer booked meals are delivered in the 8 weeks from first release?
- scenario: Delphi round 1 left decision PDC-44 open-pm. The panel benchmarked mature logistics near 99% and left the line to the PM.
- example: Keep decision PDC-44: fail if 90% or fewer booked meals are delivered in the 8 weeks from first release. Wrong behaviour: booked meals stay booked or ready past their slot and are not delivered.
- recommendation: A — Outline Q38 already set this kill to match success inverted. Tightening or loosening now would reopen a line the PM set on reshape.
- rests-on: Outline Q38 set the kill as 90% or fewer delivered in 8 weeks [observed: docs/outline/INIT-HF-001.md]; Delphi round 1 left decision PDC-44 open-pm [observed: docs/delphi/INIT-HF-001/rounds/1/report.md]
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
- answered-by: acting
- round: 1
- applies-to: 1
- targets: PDC-44

## Q3 — Success threshold PDC-04 · round 1, 3 of 5

- question: Should INIT-HF-001 keep decision PDC-04: more than 90% of booked meals delivered in the 8 weeks from first release?
- scenario: Delphi round 1 left decision PDC-04 open-pm. The counted thing matches meal-subscription handover. The 90% figure is this item's own line.
- example: Keep decision PDC-04: more than 90% of booked meals delivered in the 8 weeks from first release. Count lands in the meal booking record.
- recommendation: A — The PM already set more than 90% on the outline. Changing it now would split success from the kill line Delphi is asking to keep.
- rests-on: Outline success is more than 90% of booked meals delivered in 8 weeks [observed: docs/outline/INIT-HF-001.md]; Delphi round 1 left decision PDC-04 open-pm [observed: docs/delphi/INIT-HF-001/rounds/1/report.md]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Keep decision PDC-04: more than 90% of booked meals delivered in 8 weeks | Matches the outline success measure the PM already set | 90% is a weak bar next to mature meal-kit logistics |
| **B** | Raise decision PDC-04 to more than 95% delivered | Closer to published last-mile floors | A first release may miss 95% while still delivering most meals |
| **C** | Lower decision PDC-04 to more than 80% delivered | Easier first-release bar | Success would sit below the kill line already set |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A — Keep decision PDC-04: more than 90% of booked meals delivered in 8 weeks
- answered-by: acting
- round: 1
- applies-to: 1
- targets: PDC-04

## Q4 — Guardrail PDC-05 · round 1, 4 of 5

- question: Should INIT-HF-001 keep decision PDC-05: cancelled booked meals stay under 10% of booked meals in the 8 weeks from first release?
- scenario: Delphi round 1 left decision PDC-05 open-pm. Meal plans publish skip and cancel cutoffs. None uses this 10% cancelled-meal guardrail.
- example: Keep decision PDC-05: cancelled booked meals stay under 10% of booked meals in the 8 weeks from first release.
- recommendation: A — The PM already set cancelled booked meals under 10%. Dropping the guardrail would leave success without the line the outline requires.
- rests-on: Outline guardrail is cancelled booked meals under 10% in 8 weeks [observed: docs/outline/INIT-HF-001.md]; Delphi round 1 left decision PDC-05 open-pm [observed: docs/delphi/INIT-HF-001/rounds/1/report.md]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Keep decision PDC-05: cancelled booked meals stay under 10% in those 8 weeks | Matches the outline guardrail the PM already set | 10% is this item's own line, not a published cancel rate |
| **B** | Tighten decision PDC-05 to cancelled booked meals under 5% | Stricter cancel control | Pause, skip, and a 24-hour cancel timeline may push cancels above 5% |
| **C** | Drop decision PDC-05 | One less count | The outline requires a guardrail beside success |

- raiser: product-manager
- blocks: true
- kind: success
- answer: A — Keep decision PDC-05: cancelled booked meals stay under 10% in those 8 weeks
- answered-by: acting
- round: 1
- applies-to: 1
- targets: PDC-05

## Q5 — Count rules for booked versus delivered · round 1, 5 of 5

- question: For INIT-HF-001, which meals sit in the booked denominator, and when does a handover count as delivered?
- scenario: All three Delphi experts asked whether cancelled meals stay in the booked count, whether a late handover still counts as delivered, and whether meals whose slot has not passed are in the 8-week rate. Spec would otherwise guess.
- example: Booked count includes every meal booked for a slot in the window, including later cancelled meals. Delivered means marked delivered, including after the slot. Meals whose slot has not passed stay out of the rate until the slot passes. Cancelled meals also count on the guardrail.
- recommendation: A — The meal booking record keeps cancelled rows, and a late handover still means the subscriber received the meal. Leaving future slots out until they pass stops an unfinished week from looking like a miss.
- rests-on: Meal booking records are not deleted [observed: docs/prd/INIT-HF-001/1.md]; Delphi experts asked the denominator, late handover, and future-slot questions [observed: docs/delphi/INIT-HF-001/rounds/1/expert-domain-assessment.md]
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
- answered-by: acting
- round: 1
- applies-to: 1
- targets: PDC-04
