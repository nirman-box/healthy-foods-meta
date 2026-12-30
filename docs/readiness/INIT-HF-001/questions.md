---
contract-version: "3"
skill: run-readiness
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: nirman-box/healthy-foods-meta
role: product-manager
lane: pm
act: judge
actor: cursor-agent
actor-type: agent
model: grok-4.7
on-behalf-of: Ankit Verma
---

# Questions — INIT-HF-001

## Q1 — Actor sign-in · round 1, 1 of 13

- question: Should actor sign-in be cut from this item, left later, or brought in so each actor signs in before they act?
- scenario: A subscriber starts a plan, kitchen staff mark a meal, a delivery person marks delivered, and admin opens every order. Candidate 1 refuses another actor’s action (requirement REQ-17, requirement REQ-28, requirement REQ-29, requirement REQ-30, requirement REQ-31, requirement REQ-32) but never says how the product knows who is acting. Spec would otherwise guess whether those refusals can hold in this phase.
- example: Actor sign-in is in this item: each actor signs in before they act. Someone who is not the subscriber, kitchen staff, the delivery person, or admin is refused and sees message MSG-10.
- recommendation: C — The chosen shape has four people acting on the same orders, and the candidate already refuses the wrong actor. Without sign-in, spec would guess how those refusals work. Cut or later would leave that guess in this phase.
- rests-on: Candidate 1 lists actor sign-in as discovered surface [observed: docs/prd/INIT-HF-001/1.md]; unauthorized plan, book, pay, kitchen, delivery, and admin actions are refused with message MSG-10 [observed: docs/prd/INIT-HF-001/1.md REQ-17, REQ-28–REQ-32]; the outline names subscriber, kitchen staff, delivery person, and admin, and does not name sign-in [observed: docs/outline/INIT-HF-001.md ## actors]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Cut: this item does not add actor sign-in; each actor still acts, and unauthorized attempts are refused only as requirement REQ-17 and requirement REQ-28 through requirement REQ-32 already say | Keeps the 8-week phase on plan, book, pay, kitchen, delivery, and admin | Spec still has to guess how the product knows the subscriber from kitchen, delivery, or admin |
| **B** | Later: actor sign-in waits for a later phase; this phase uses the same refusals without a named sign-in | Same first-phase size as a cut, and sign-in is named for later | This phase still cannot tell one actor from another when a meal is marked or an order list is opened |
| **C** | Bring in: each actor signs in before they act; a person who is not that actor still sees message MSG-10 | Kitchen, delivery, admin, and the subscriber can act as themselves, which the chosen shape already requires | Adds a surface the outline did not list, inside the 8-week appetite |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: each user signin in- subscriber can sign up- use email sign up for now- future- social login+mobile number. kitchen and delivery users can login- but user addition is done through admi screen. admin also needs to sign up- first logged in user is automatically be given admin access
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-18, R18

## Q2 — Drop-off address · round 1, 2 of 13

- question: Should drop-off address capture be cut from this item, left later, or brought in so the subscriber sets a drop-off the delivery person sees?
- scenario: Journey JRN-04 has the delivery person open ready meals and see the ready meal and the drop-off. Outline Q10 already lets the delivery person see the drop-off, but candidate 1 never says how that drop-off is captured. Spec would otherwise guess where the address comes from.
- example: Drop-off address capture is in this item: the subscriber sets a drop-off, and the delivery person sees that drop-off with the ready meal.
- recommendation: C — Outline Q10 already lets the delivery person see the drop-off, and journey JRN-04 already shows it. Without capture, spec would guess the address. Cut or later would leave delivery without the drop-off this shape already uses.
- rests-on: Candidate 1 lists drop-off address capture as discovered surface [observed: docs/prd/INIT-HF-001/1.md]; the delivery person sees the ready meal and drop-off on journey JRN-04 [observed: docs/prd/INIT-HF-001/1.md JRN-04]; outline Q10 lets the delivery person see the ready meal and drop-off [observed: docs/outline/INIT-HF-001.md Q10]; the outline in-scope list does not name drop-off capture [observed: docs/outline/INIT-HF-001.md ## scope]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Cut: this item does not capture a drop-off; the delivery person still sees the ready meal, and handover has no address in this phase | Keeps the 8-week phase on plan, book, pay, kitchen, delivery marks, and admin | The delivery person cannot fulfil outline Q10’s drop-off, and a booked meal has nowhere named to go |
| **B** | Later: drop-off capture waits for a later phase; this phase delivers without a captured address | Same first-phase size as a cut, and drop-off is named for later | This phase still cannot show the delivery person the drop-off the outline already granted |
| **C** | Bring in: the subscriber sets a drop-off, and the delivery person sees that drop-off with the ready meal | Delivery can act on the exposure outline Q10 already decided | Adds address capture the outline did not list, inside the 8-week appetite |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: drop off using maps navigation- subscriber sets address and location pin- same is visible to delivery person
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-19, PDC-32, R18

## Q3 — Meal identity · round 1, 3 of 13

- question: Should a meal identity for each booked slot be cut from this item, left later, or brought in so a booked meal names the meal, without a nutrition catalog?
- scenario: A subscriber books a meal for a slot, and kitchen staff see the booked meal and mark it ready or cancelled. Candidate 1 never says what meal was booked. A nutrition catalog is already out of scope. Spec would otherwise guess what kitchen prepares and what the subscriber booked.
- example: Meal identity is in this item: a booked meal names the meal for that slot, without a nutrition catalog. Kitchen staff see that meal name when they mark it ready or cancelled.
- recommendation: C — Kitchen marks a booked meal ready, and the subscriber books a meal for a slot. Without a meal name, spec would guess what was booked. Cut or later would leave this phase booking a slot with no meal to prepare.
- rests-on: Candidate 1 lists meal identity for a booked slot as discovered surface [observed: docs/prd/INIT-HF-001/1.md]; a subscriber books a meal for a slot [observed: docs/prd/INIT-HF-001/1.md REQ-03]; kitchen staff see the booked meal and mark it ready or cancelled [observed: docs/prd/INIT-HF-001/1.md REQ-08]; a nutrition catalog and recommendations are out of scope [observed: docs/outline/INIT-HF-001.md ## non-goals]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Cut: this item does not name the meal on a booked slot; a booking is only a slot, and kitchen marks that slot ready or cancelled | Keeps the 8-week phase smaller, and stays clear of the catalog that is already out | Kitchen cannot tell which meal to prepare, and the subscriber cannot see what they booked |
| **B** | Later: meal identity waits for a later phase; this phase books a slot without naming the meal | Same first-phase size as a cut, and meal identity is named for later | This phase still leaves kitchen and the subscriber without the meal the booking is for |
| **C** | Bring in: a booked meal names the meal, without a nutrition catalog | Kitchen can prepare the booked meal, and the subscriber can see what they booked | Adds a meal name the outline did not list, inside the 8-week appetite |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: kitchen staff should see the meal- so thy are able to check and confirm the correct meal is delivered- also they should see the slot-
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-20, R18

## Q4 — Kill line on undelivered meals · round 1, 4 of 13

- question: Should assumption ASM-03 — undelivered booked meals stay at or below 30% in the 8 weeks from first release — be confirmed, or treated as already refuted?
- scenario: The outline set the kill line: the shape fails if undelivered booked meals are above 30% in those 8 weeks. Candidate 1 records this as evidence none, so it is asked as a fact the product-manager can close. If it is already known to fail, this is a reshape now, not after later rounds.
- example: ASM-03 is refuted: undelivered booked meals will be above 30% in the 8 weeks from first release. Booked meals stay booked or ready past their slot and are not delivered.
- recommendation: A — Nothing in this run shows the undelivered rate is already above 30%. Confirming keeps the outline kill line; refuting it now needs a replacement in this round or a reshape.
- rests-on: Assumption ASM-03 is the open kill assumption, evidence none, shown false by undelivered booked meals above 30% in the 8 weeks from first release [observed: docs/prd/INIT-HF-001/1.md ASM-03]; the outline kill line is undelivered booked meals above 30% in those 8 weeks, wrong behaviour that booked meals stay booked or ready past their slot and are not delivered [observed: docs/outline/INIT-HF-001.md ## kill-assumption]; problem evidence of the brief is none [observed: docs/outline/INIT-HF-001.md ## problem]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: undelivered booked meals stay at or below 30% in the 8 weeks from first release | The chosen shape stays, and the kill line stays as the outline set it | Nothing in this run shows that rate; the 8 weeks of use have not happened | confirmed |
| **B** | Refuted: undelivered booked meals will be above 30% in those 8 weeks; booked meals stay booked or ready past their slot and are not delivered | Stops this shape before more rounds rest on a kill that is already false | The item leaves this candidate unless a replacement shape or scope is decided this round | refuted |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: refute
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-03
- evidence: none
- asked-to: product-manager
- checked-by: product-manager, owner reply refute in this readiness round

## Q5 — Replacement after the kill · round 1, 5 of 14

- question: Now that assumption ASM-03 is refuted, which replacement should this item take: a different shape, a scope cut of delivery, or no replacement so the outline is reshaped?
- scenario: The chosen shape is subscriber plans and pays, kitchen marks ready or cancelled, a delivery person delivers, and admin tracks orders. That shape rested on undelivered booked meals staying at or below 30%. You closed that kill as refuted. A replacement decided here lets the candidate be revised; no replacement sends the item back to reshape the outline.
- example: ASM-03 is replaced by a shape change: partner kitchens and riders fulfil a repeating plan without a dedicated subscriber place; admin tracks orders. The subscriber-kitchen-delivery-admin shape is not this item’s shape.
- recommendation: C — The refuted kill is the outline’s own fail line for the chosen shape, and delivery is a first-release must. Partner fulfilment was already not chosen, and cutting delivery would drop a must-hold of this item. Reshape lets the outline set the replacement.
- rests-on: Assumption ASM-03 is closed refuted in this round [observed: Q4]; the chosen shape is subscriber plans and pays, kitchen marks ready or cancelled, delivery person delivers, admin tracks orders [observed: docs/outline/INIT-HF-001.md Q9]; scope item SCP-03 deliver a booked meal is in first_release_must [observed: docs/prd/INIT-HF-001/1.md objective]; partner fulfilment without a subscriber place was not chosen [observed: docs/outline/INIT-HF-001.md shapes]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Shape: partner kitchens and riders fulfil a repeating plan without a dedicated subscriber place; admin still tracks orders | Uses a shape the outline already considered, and does not rest on the refuted subscriber-place delivery kill | Subscriber actions split, and partner riders can still leave meals undelivered |
| **B** | Scope-change: cut delivery of a booked meal from this phase; the subscriber still starts a plan, books, and pays, and kitchen still marks ready or cancelled | Removes the delivery path the refuted kill named | Scope item SCP-03 is a first-release must, and the objective is that a subscriber receives booked meals |
| **C** | No replacement this round: keep the refuted kill, and reshape the outline | The outline can set a new kill, shape, or delivery line with the refutation in view | This candidate stops, and later readiness rounds wait on a new outline |

- raiser: product-manager
- blocks: true
- kind: shape
- answer: C — No replacement this round: keep the refuted kill, and reshape the outline
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-03

## Q6 — Payment details retention · round 1, 6 of 14

- question: How long are payment details kept, who can see them, and on what basis?
- scenario: A subscriber pays for the plan, and payment details go to the payment gateway. Candidate 1 leaves retention and basis open. Spec would otherwise guess how long those details stay and why they are held.
- example: Payment details go to the payment gateway, seen by the payment gateway and the subscriber. They are kept only for the pay attempt. Basis: payment.
- recommendation: A — Payment details are forwarded for the pay attempt, and the candidate already limits who sees them to the gateway and the subscriber. Keeping them only for that attempt is the default. A longer hold adds viewers or time the pay step does not need.
- rests-on: Payment details retention and basis were open on candidate 1 [observed: docs/prd/INIT-HF-001/1.md]; payment details go to the payment gateway, seen by the payment gateway and the subscriber [observed: docs/prd/INIT-HF-001/1.md nfr]; outline Q11 keeps payment details to the payment gateway, seen by the gateway and the subscriber [observed: docs/outline/INIT-HF-001.md Q11]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Keep payment details only for the pay attempt; seen by the payment gateway and the subscriber; basis: payment | Matches the pay step, and details do not outlast the attempt | A failed or partial pay has no later record of the details on the plan |
| **B** | Keep payment details while the plan exists; seen by the payment gateway and the subscriber; basis: payment | A later pay retry can reuse what was held | Payment details stay after the attempt, which the pay step does not need |
| **C** | Keep payment details through the 8-week success window; seen by the payment gateway, the subscriber, and admin; basis: payment | Admin can inspect a pay mismatch during the success window | Admin was not named as a viewer of payment details, and the details outlast the attempt |

- raiser: product-manager
- blocks: true
- kind: data-flow
- answer: payments details stay in application and management of payment at payment gateway is managed by the gateway provider- admin should be able to track payments- subscriptions and tag them to users so that it can audit, and provide support as required.
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-23, R7b

## Q7 — Diet profile retention · round 1, 7 of 14

- question: How long is the diet profile kept, who can see it, and on what basis?
- scenario: A subscriber sets a diet profile on the repeating plan, and kitchen staff see it to prepare the meal. Candidate 1 leaves retention and basis open. Spec would otherwise guess how long the diet profile stays and why it is held.
- example: The diet profile is kept on the repeating plan, seen by the subscriber and kitchen staff. It is kept while the plan exists. Basis: meal preparation.
- recommendation: A — The diet profile shapes meals on the repeating plan, and kitchen staff already see it. Keeping it while the plan exists is the default. A shorter hold would drop the profile between meals; adding admin as a viewer is not in the outline data flow.
- rests-on: Diet profile retention and basis were open on candidate 1 [observed: docs/prd/INIT-HF-001/1.md]; the diet profile is kept on the repeating plan, seen by the subscriber and kitchen staff [observed: docs/prd/INIT-HF-001/1.md nfr]; outline Q11 keeps the diet profile on the plan, seen by the subscriber and kitchen staff [observed: docs/outline/INIT-HF-001.md Q11]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Keep the diet profile while the plan exists; seen by the subscriber and kitchen staff; basis: meal preparation | Kitchen can prepare meals for as long as the plan runs | The diet profile stays after a pause, until the plan itself ends |
| **B** | Keep the diet profile only for the current booked meal; seen by the subscriber and kitchen staff; basis: meal preparation | Least hold of personal diet data | Kitchen cannot use the profile on the next booked meal of the same plan |
| **C** | Keep the diet profile through the 8-week success window; seen by the subscriber, kitchen staff, and admin; basis: meal preparation | Admin can support a diet complaint during the success window | Admin was not named as a viewer of the diet profile |

- raiser: product-manager
- blocks: true
- kind: data-flow
- answer: A — Keep the diet profile while the plan exists; seen by the subscriber and kitchen staff; basis: meal preparation
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-24, PDC-33, R7b

## Q8 — Meal booking record retention · round 1, 8 of 14

- question: How long is the meal booking record kept, who can see it, and on what basis?
- scenario: Booked, ready, cancelled, and delivered counts land on the meal booking record. Kitchen staff, the delivery person, and admin see those counts. Candidate 1 leaves retention and basis open. Spec would otherwise guess how long the record stays and why it is held.
- example: The meal booking record holds booked, ready, cancelled, and delivered counts, seen by kitchen staff, the delivery person, and admin. It is kept through the 8-week success window. Basis: booked-versus-delivered count.
- recommendation: A — Success and the guardrail are counted over 8 weeks from first release, and the count lands in the meal booking record. Keeping the record through that window is the default. A shorter hold would drop the measure; a longer hold is more than the outline window needs.
- rests-on: Meal booking record retention and basis were open on candidate 1 [observed: docs/prd/INIT-HF-001/1.md]; booked, ready, cancelled, and delivered counts are kept on the meal booking record, seen by kitchen staff, delivery person, and admin [observed: docs/prd/INIT-HF-001/1.md nfr]; the success window is 8 weeks from first release and the count lands in the meal booking record [observed: docs/outline/INIT-HF-001.md ## success-measure]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Keep the meal booking record through the 8-week success window; seen by kitchen staff, the delivery person, and admin; basis: booked-versus-delivered count | The success measure and guardrail can be counted for the full window | The record ends when the 8-week window ends, so later audit of older meals is gone |
| **B** | Keep the meal booking record while the plan exists; seen by kitchen staff, the delivery person, and admin; basis: booked-versus-delivered count | A plan that runs past 8 weeks still has its meal history | The hold is longer than the success window the outline set |
| **C** | Keep the meal booking record only until the meal is delivered or cancelled; seen by kitchen staff, the delivery person, and admin; basis: booked-versus-delivered count | Least hold of order data | The 8-week success count and cancelled-meal guardrail cannot be measured |

- raiser: product-manager
- blocks: true
- kind: data-flow
- answer: don't delete any records- this is a continuing business- only dashboard can do the slicing to show metics to admin
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-25, R7b

## Q9 — Untrusted input handling · round 1, 9 of 14

- question: How is each untrusted input made safe: diet profile, payment details, drop-off, kitchen ready or cancelled mark, and delivery delivered mark?
- scenario: Those inputs are stored, forwarded, or shown back. Candidate 1 leaves handling open. Spec would otherwise guess what is rejected, what is stored, and whether raw payment details are shown. The inputs can take different handling, so one option may accept the default for some and not others.
- example: Diet profile, payment details, drop-off, kitchen marks, and delivery marks reject empty or over-long values. Raw payment details are not rendered. Drop-off address and pin must be present before the delivery person sees them.
- recommendation: B — Q2 brought in address and pin, and Q6 keeps payment details in the application. Those two inputs need more than a shared length check. Marks and the diet profile can still use the default length check.
- rests-on: Untrusted input handling was open on candidate 1 [observed: docs/prd/INIT-HF-001/1.md]; untrusted inputs are diet profile, payment details, drop-off, kitchen marks, and delivery marks [observed: docs/prd/INIT-HF-001/1.md nfr]; Q2 brought in subscriber address and location pin shown to the delivery person [observed: Q2]; Q6 keeps payment details in the application [observed: Q6]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | For every listed input: reject empty or over-long values; do not render raw payment details | One handling rule covers diet, pay, drop-off, and marks | Drop-off pin and diet text may need a tighter check than length alone |
| **B** | Apply A to diet profile, kitchen mark, and delivery mark; drop-off address and pin must be present before the delivery person sees them; payment details stay in the application and are never shown raw | Matches Q2 drop-off and Q6 payment hold, and still hides raw payment details | More rules for spec to carry than a single default |
| **C** | Apply A only to kitchen and delivery marks; diet profile, payment details, and drop-off are stored as entered | Marks stay constrained | Diet text, payment details, and drop-off can be empty, over-long, or shown raw |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: B — Apply A to diet profile, kitchen mark, and delivery mark; drop-off address and pin must be present before the delivery person sees them; payment details stay in the application and are never shown raw
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-26, R7a

## Q10 — Wait bound · round 1, 10 of 14

- question: After what wait does a save, pay, mark, or read become failure?
- scenario: A subscriber, kitchen staff, the delivery person, or admin waits on a save, pay, mark, or read. Candidate 1 shows message MSG-11 until the wait bound, then message MSG-12 or message MSG-06. The bound was still open. Spec would otherwise guess the duration. The bound must be a duration.
- example: A save, pay, mark, or read shows message MSG-11 while it is in flight. After 30 seconds it becomes failure: message MSG-12, or message MSG-06 if payment is still unpaid.
- recommendation: A — One duration is enough for this phase, and 30 seconds is the candidate default. A longer pay-only bound can wait until real waits are seen. The bound must stay a duration, not “until it finishes.”
- rests-on: The wait bound was open on candidate 1, default 30 seconds [observed: docs/prd/INIT-HF-001/1.md]; waits show message MSG-11 and become failure after the bound [observed: docs/prd/INIT-HF-001/1.md nfr]; requirement REQ-13 shows message MSG-11 until the wait bound, then message MSG-12 [observed: docs/prd/INIT-HF-001/1.md REQ-13]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | 30 seconds: after 30 seconds the wait becomes failure and the actor sees message MSG-12, or message MSG-06 if payment is still unpaid | One bound for every wait, matching the candidate default | A slow payment gateway may fail a pay that would have succeeded after 30 seconds |
| **B** | 60 seconds: after 60 seconds the wait becomes failure and the actor sees message MSG-12, or message MSG-06 if payment is still unpaid | More room for a slow pay or save | Every actor waits longer before they can retry |
| **C** | 30 seconds for save, mark, and read; 60 seconds for payment | Pay can take longer than a plan save | Two bounds for spec to carry, and actors see different waits |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: B- payment gateway- 5 mins
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-27, R4

## Q11 — Message wording · round 1, 11 of 14

- question: What words does each refusal, error, empty state, and wait show?
- scenario: A subscriber, kitchen staff, the delivery person, or admin meets a cancel-after-timeline refusal, a failed pay, an empty list, an unauthorized action, a wait, or a failed save. Candidate 1 leaves wording open, with default words on each message. Exact words are a two-way door; what happened and what to do next still need to be settled. Messages can take different words, so one option may accept the defaults for some and not others.
- example: Message MSG-05 This meal can no longer be cancelled. You can pause or skip a later meal on the plan. Message MSG-06 Payment did not go through. The plan is unpaid. You can try paying again. Message MSG-07 There is no booked meal to mark. Check again when a subscriber books. Message MSG-08 There is no ready meal to deliver. Check again when kitchen marks a meal ready. Message MSG-09 There are no orders yet. Check again after a subscriber books. Message MSG-10 You cannot do that on this order. Use the action for your role. Message MSG-11 Still working. Stay on this step. A save, mark, or read can take up to 60 seconds. A pay can take up to 5 minutes. Message MSG-12 That did not finish. Try again.
- recommendation: B — The defaults already say what happened and what to do next. Q10 set two wait bounds, so the wait message should name them. Other messages can keep their defaults.
- rests-on: Message wording was open on candidate 1, default each MSG default [observed: docs/prd/INIT-HF-001/1.md]; message MSG-11 default words are Still working. Stay on this step. [observed: docs/prd/INIT-HF-001/1.md MSG-11]; Q10 set 60 seconds for a save, mark, or read and 5 minutes for payment [observed: Q10]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Use every default: message MSG-05, message MSG-06, message MSG-07, message MSG-08, message MSG-09, message MSG-10, message MSG-11, and message MSG-12 as written on candidate 1 | Each message already says what happened and what to do next | The defaults may not match the 60-second and 5-minute wait bounds from Q10 |
| **B** | Use the defaults, and change message MSG-11 to name the wait: still working, stay on this step, a save mark or read can take up to 60 seconds, a pay can take up to 5 minutes | Wait copy matches the bounds Q10 set | Wait copy is longer than the default |
| **C** | Use the defaults for message MSG-05, message MSG-07, message MSG-08, message MSG-09, message MSG-10, and message MSG-12; rewrite message MSG-06 and message MSG-11 | Pay and wait copy can be rewritten | Leaves two messages unsettled unless the rewrite is given now |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: B — Use the defaults, and change message MSG-11 to name the wait: still working, stay on this step, a save mark or read can take up to 60 seconds, a pay can take up to 5 minutes
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-28, R16

## Q12 — Problem evidence unknown · round 1, 12 of 14

- question: Is assumption ASM-01 confirmed — problem frequency, cost, and source are unknown — or refuted?
- scenario: Outline Q1 recorded evidence none: no frequency, cost, or source. Candidate 1 carries that as open assumption ASM-01, a fact the product-manager can check now. Success still counts booked versus delivered if demand stays unmeasured. This is a checkable fact, so confirmed and refuted come first.
- example: Assumption ASM-01 is confirmed: problem frequency, cost, and source are unknown. Evidence none. Success still counts booked versus delivered.
- recommendation: A — The brief is one line with no counts, and outline Q1 already recorded evidence none. Confirming keeps that honest. Refuting it now would need observed numbers this run does not have.
- rests-on: Assumption ASM-01 is open, evidence none: problem frequency, cost, and source are unknown [observed: docs/prd/INIT-HF-001/1.md ASM-01]; outline problem evidence is none, frequency unknown, cost unknown, source not given [observed: docs/outline/INIT-HF-001.md ## problem]; the intake ask is one sentence naming a delivery app for subscribed healthy meals [observed: intake ## intake]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: problem frequency, cost, and source are unknown; no count, cost, or source is available for this item | Matches outline Q1 and the brief, which gives no counts | Success still rests on unmeasured demand | confirmed |
| **B** | Refuted: problem frequency, cost, and source are known, and the candidate should carry those observed values | Success can rest on observed demand | This run has no observed frequency, cost, or source to quote | refuted |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: A — Confirmed: problem frequency, cost, and source are unknown; no count, cost, or source is available for this item
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-01
- evidence: none
- asked-to: product-manager
- checked-by: product-manager, docs/outline/INIT-HF-001.md Q1 and docs/intake/INIT-HF-001.md

## Q13 — Cancel timeline · round 1, 13 of 14

- question: Is assumption ASM-02 confirmed — the cancel timeline is currently 24 hours and the business can change it — or refuted?
- scenario: A subscriber can cancel a booked meal before the cancel timeline. Outline Q13 set that timeline as currently 24 hours, and said the business can change it later. Candidate 1 carries that as open assumption ASM-02, evidence assumed. Cancel-after-timeline shows message MSG-05. Confirmed and refuted come first.
- example: Assumption ASM-02 is confirmed: the cancel timeline is currently 24 hours, and the business can change it later. A subscriber who tries to cancel after 24 hours sees message MSG-05.
- recommendation: A — Outline Q13 already named 24 hours and that the business can change it. Confirming carries that decision. Refuting it needs a different current timeline; overriding it would leave the hour count unchecked.
- rests-on: Assumption ASM-02 is open, evidence assumed: the cancel timeline is currently 24 hours and the business can change it [observed: docs/prd/INIT-HF-001/1.md ASM-02]; outline Q13 reply set subscriber cancel before a set timeline, currently 24 hours, business can change it later [observed: docs/outline/INIT-HF-001.md Q13]; requirement REQ-05 refuses cancel after the cancel timeline and shows message MSG-05 [observed: docs/prd/INIT-HF-001/1.md REQ-05]
- options:

| option | text | pros | cons | closes |
|---|---|---|---|---|
| **A** | Confirmed: the cancel timeline is currently 24 hours, and the business can change it later | Matches outline Q13, and requirement REQ-04 and requirement REQ-05 can use 24 hours until the business changes it | The 24 hours still rests on the PM’s Q13 reply, not on a separate written policy | confirmed |
| **B** | Refuted: the current cancel timeline is not 24 hours; cancel uses whatever timeline the business sets | Stops the candidate using a wrong hour count | Requirement REQ-04 and requirement REQ-05 need the replacement timeline in this round | refuted |
| **C** | Overridden: keep 24 hours as the working timeline without a further check; the business can still change it later | The candidate can go on with a named bound | The 24 hours stays unchecked | overridden |

- raiser: product-manager
- blocks: true
- kind: assumption
- answer: the expectation is that is a configuration set by admin- default - 24 hrs
- answered-by: owner
- round: 1
- applies-to: 1
- targets: ASM-02
- evidence: assumed
- asked-to: product-manager
- checked-by: product-manager, docs/outline/INIT-HF-001.md Q13

## Q14 — Subscriber notices · round 1, 14 of 14

- question: Should subscriber notices of ready, cancelled, or delivered be cut from this item, left later, or brought in?
- scenario: Kitchen marks a meal ready or cancelled, and the delivery person marks it delivered. Candidate 1 leaves subscriber notices as discovered surface, default later: the subscriber can read meal state on the plan. Spec would otherwise guess whether the subscriber is told when the meal changes. This question does not block spec if the default stands.
- example: Subscriber notices of ready, cancelled, or delivered wait for a later phase. In this phase the subscriber can read meal state on the plan.
- recommendation: B — The job is receiving booked meals, and the subscriber can already read meal state on the plan. Notices are useful, but the job does not fail without them in this phase. Later keeps the 8-week appetite on plan, book, pay, kitchen, delivery, and admin.
- rests-on: Subscriber notices were discovered surface on candidate 1, default later [observed: docs/prd/INIT-HF-001/1.md]; kitchen staff mark a meal ready or cancelled [observed: docs/prd/INIT-HF-001/1.md REQ-08]; the delivery person marks a meal delivered [observed: docs/prd/INIT-HF-001/1.md REQ-09]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Cut: this item does not notify the subscriber; the subscriber reads meal state on the plan | Smallest first phase | The subscriber is not told when kitchen or delivery changes the meal |
| **B** | Later: subscriber notices wait for a later phase; this phase the subscriber can read meal state on the plan | Matches the candidate default, and the subscriber can still see state | The subscriber must open the plan to learn ready, cancelled, or delivered |
| **C** | Bring in: the subscriber is notified when a meal is ready, cancelled, or delivered | The subscriber learns the meal change without opening the plan | Adds a notice surface the outline did not list, inside the 8-week appetite |

- raiser: product-manager
- blocks: false
- kind: scope-change
- answer: share the meal lifecycle to the subscriber-
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-31, R18

## Q15 — Who names the meal · round 3, 1 of 3

- question: Who names the meal on a booked slot for work item INIT-HF-001?
- scenario: A subscriber books a meal for a slot (requirement REQ-03) and kitchen staff open that booked meal (requirement REQ-38). Open question OPQ-01 is still open: who names the meal. Readiness Q3 already brought meal identity in so kitchen staff see the meal and the slot, but it did not settle who names the meal. Spec would otherwise guess whether the subscriber, kitchen staff, or admin names it.
- example: When a subscriber books a meal for a slot, the subscriber names the meal. Kitchen staff see that name and the slot.
- recommendation: A — Open question OPQ-01’s default already has the subscriber name the meal at booking, and requirement REQ-03 already shows the subscriber the meal and the slot. Kitchen staff naming or admin naming would add a step readiness Q3 did not require.
- rests-on: Open question OPQ-01 default has the subscriber name the meal when booking and kitchen see that name and the slot [observed: docs/prd/INIT-HF-001/1.md OPQ-01]; readiness Q3 brought in that kitchen staff see the meal and the slot [observed: Q3]; requirement REQ-03 has the subscriber book a meal for a slot and see the meal and the slot [observed: docs/prd/INIT-HF-001/1.md REQ-03]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | The subscriber names the meal when booking; kitchen staff see that name and the slot | Matches open question OPQ-01’s default, and requirement REQ-03 already has the subscriber see the meal and the slot | The subscriber must supply a meal name the product does not list from a catalog |
| **B** | Kitchen staff name the meal for each slot; the subscriber sees that name when they book | Kitchen staff name what they will prepare | The subscriber cannot name the meal they book, and kitchen staff must name every slot before booking |
| **C** | Admin names the meal for each slot; the subscriber and kitchen staff see that name | One named list of meals without a nutrition catalog | Adds an admin naming step the outline did not list, inside the 8-week appetite |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: meals are pre set by admin- he creates the meals in the admin portal- new meals are added and exisitng ones can be removed aswell. In case of removal the meal plan needs transfer confirmation to new meal plan by the admin
- answered-by: owner
- round: 3
- applies-to: 1
- targets: PDC-36

## Q16 — Sign-in email and password · round 3, 2 of 4

- question: How are sign-in email and password made safe on work item INIT-HF-001?
- scenario: A subscriber signs up with email and signs in (requirement REQ-34). Kitchen staff or the delivery person signs in after admin added them (requirement REQ-35). The first person who signs up becomes admin (requirement REQ-36). Open question OPQ-02 is still open: how sign-in email and password are made safe. Spec would otherwise guess what is rejected and whether a password is shown. Email and password can take different handling, so one option may accept the default for one input and not the other. Round 3 now has 4 questions because readiness Q15 added admin meal create and remove as discovered surface still to ask.
- example: Sign-in email is rejected when it is empty or malformed. A password is never shown.
- recommendation: A — Open question OPQ-02’s default already rejects empty or malformed email and never shows a password. Showing a password to admin, or storing a malformed email, would leave sign-in less safe than that default.
- rests-on: Open question OPQ-02 default is reject empty or malformed email and never show a password [observed: docs/prd/INIT-HF-001/1.md OPQ-02]. Requirement REQ-34 has a subscriber sign up with email and sign in [observed: docs/prd/INIT-HF-001/1.md REQ-34]. Untrusted input handling for sign-in email and password waits on open question OPQ-02 [observed: docs/prd/INIT-HF-001/1.md nfr]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Apply the default to both: reject empty or malformed sign-in email, and never show a password | Matches open question OPQ-02’s default, and a password is not shown back | A malformed email is refused, so the actor must correct it before sign-in |
| **B** | Apply the default to sign-in email only: reject empty or malformed email. A password is stored and may be shown to admin | Admin can read a password when supporting an account | A shown password is a user-visible secret, which the default never shows |
| **C** | Apply the default to password only: never show a password. Sign-in email is stored as entered, including empty or malformed | Sign-up is not blocked on email shape | An empty or malformed email can be stored and used to sign in |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: this is engineering decision and well teken in design phase- not a product call-
- answered-by: owner
- round: 3
- applies-to: 1
- targets: PDC-37

## Q17 — Sign-in email retention · round 3, 3 of 4

- question: Where is sign-in email kept, who can see it, how long is it kept, and on what basis for work item INIT-HF-001?
- scenario: A subscriber signs up with email and signs in (requirement REQ-34). Kitchen staff or the delivery person signs in after admin added them (requirement REQ-35). The first person who signs up becomes admin (requirement REQ-36). Open question OPQ-03 is still open: where sign-in email is kept, who sees it, how long, and on what basis. Spec would otherwise guess the hold, the viewers, and the basis.
- example: Sign-in email is kept on the account while the account exists. That actor and admin see it. Basis: sign-in.
- recommendation: A — Open question OPQ-03's default already keeps the email on the account while the account exists, seen by that actor and admin, for sign-in. A shorter hold would drop sign-in between visits, and adding kitchen staff or the delivery person as viewers is not needed for them to act on meals.
- rests-on: Open question OPQ-03 default is kept on the account while the account exists and seen by that actor and admin with basis sign-in [observed: docs/prd/INIT-HF-001/1.md OPQ-03]; requirement REQ-34 has a subscriber sign up with email and sign in [observed: docs/prd/INIT-HF-001/1.md REQ-34]; sign-in email retention waits on open question OPQ-03 [observed: docs/prd/INIT-HF-001/1.md nfr]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Keep sign-in email on the account while the account exists. That actor and admin see it. Basis: sign-in | Matches open question OPQ-03's default, and the actor can sign in for as long as the account exists | The email stays after a pause, until the account itself ends |
| **B** | Keep sign-in email only for the sign-in attempt. That actor sees it. Basis: sign-in | Least hold of the email | The actor cannot sign in again from a kept account email |
| **C** | Keep sign-in email on the account while the account exists. That actor, admin, kitchen staff, and the delivery person see it. Basis: sign-in | Kitchen staff and the delivery person can match a meal to a signed-in person | Kitchen staff and the delivery person were not named as viewers of sign-in email |

- raiser: product-manager
- blocks: true
- kind: data-flow
- answer: A — Keep sign-in email on the account while the account exists. That actor and admin see it. Basis: sign-in
- answered-by: owner
- round: 3
- applies-to: 1
- targets: PDC-38

## Q18 — Admin meal create and remove · round 3, 4 of 4

- question: Should admin meal create and remove, and meal-plan transfer confirmation on removal, be cut from this item, left later, or brought in?
- scenario: Readiness Q15 settled open question OPQ-01: meals are preset by admin, who creates meals in the admin portal, can add new meals and remove existing ones, and on removal admin confirms transfer of the meal plan to a new meal plan. The outline in-scope admin work is scope item SCP-09: admin tracks orders. Readiness Q3 already brought in meal identity so kitchen staff see the meal and the slot. Admin creating and removing meals, and transfer confirmation on removal, are beyond the outline. Spec would otherwise guess whether that admin meal list is in this phase.
- example: Admin meal create and remove, and meal-plan transfer confirmation on removal, are in this item. Admin creates meals in the admin portal, can add new meals and remove existing ones. If a meal is removed, admin confirms transfer of the meal plan to a new meal plan. Kitchen staff see the meal and the slot. A nutrition catalog stays out.
- recommendation: C — Readiness Q3 already requires kitchen staff to see the meal this phase, and readiness Q15 named admin as who presets those meals. Cut or later would leave this phase with meal identity and no admin meal list to create the meals kitchen staff must see.
- rests-on: Readiness Q15 answer is meals are preset by admin who creates meals in the admin portal and can add new meals and remove existing ones and on removal admin confirms transfer to a new meal plan [observed: Q15]; readiness Q3 brought in that kitchen staff see the meal and the slot [observed: Q3]; outline in-scope admin work is scope item SCP-09 admin tracks orders [observed: docs/outline/INIT-HF-001.md ## scope]; nutrition catalog and recommendations are out of scope [observed: docs/outline/INIT-HF-001.md ## non-goals]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Cut: this item does not add admin meal create or remove, and does not add meal-plan transfer confirmation on removal. Kitchen staff still see the meal and the slot as readiness Q3 brought in | Keeps the 8-week phase on the outline scope, including admin tracking orders | Readiness Q15 named admin as who presets meals, and a cut leaves no admin meal list in this item |
| **B** | Later: admin meal create and remove, and meal-plan transfer confirmation on removal, wait for a later phase. This phase kitchen staff still see the meal and the slot | Names the surface for later, and keeps this phase on the outline | This phase still has no admin meal list, while readiness Q15 said admin presets the meals |
| **C** | Bring in: admin creates meals in the admin portal, can add new meals and remove existing ones. If a meal is removed, admin confirms transfer of the meal plan to a new meal plan | Matches readiness Q15, and kitchen staff can see a meal admin created | Adds admin meal create, remove, and transfer confirmation the outline did not list, inside the 8-week appetite. A nutrition catalog stays out |

- raiser: product-manager
- blocks: true
- kind: scope-change
- answer: C — Bring in: admin creates meals in the admin portal, can add new meals and remove existing ones. If a meal is removed, admin confirms transfer of the meal plan to a new meal plan
- answered-by: owner
- round: 3
- applies-to: 1
- targets: R18

## Q19 — Readiness loop at the cap · round 5, 1 of 1

- question: How should work item INIT-HF-001 leave the candidate-1 readiness loop now that round 5 is at the cap and candidate 1 is still handover no?
- scenario: Candidate 1 was last revised at commit d2d463b and was not revised after rounds 3 or 4. Round 4 still found material FAIL on row R8 (assumption ASM-03 stays open after readiness Q4 closed it refuted), row R12 and row R18 (readiness Q18 brought in admin meal create and remove, which the candidate does not name), and lint FAIL on row V5 (readiness Q15, Q16, Q17 and Q18 are answered and not folded). The facts would send the loop round again. The contract cap is 5 rounds, so this round asks the owner how to leave the loop. Only the product-manager answers this question, in person.
- example: Round 5 is at the readiness cap. Candidate 1 is handover no: row R8, row R12, row R18 and row V5 still fail. The owner chooses upstream: reshape the outline, because kill assumption ASM-03 was closed refuted and readiness Q5 chose no replacement.
- recommendation: C — Row R8 has failed in rounds 1, 2, 3 and 4, readiness Q4 closed kill assumption ASM-03 refuted, and readiness Q5 already chose no replacement and reshape. Accept with a scope cut cannot close that refuted kill, and extend would spend the one extra round on a candidate that was not revised after rounds 3 or 4.
- rests-on: Candidate 1 is handover no with material FAIL on row R8, row R12 and row R18 and lint FAIL on row V5 [observed: docs/readiness/INIT-HF-001/report.md]; candidate 1 was last revised at commit d2d463b and was not revised after rounds 3 or 4 [observed: docs/prd/INIT-HF-001/1.md]; readiness Q4 closed assumption ASM-03 refuted [observed: docs/readiness/INIT-HF-001/questions.md]; readiness Q5 chose no replacement this round and reshape the outline [observed: docs/readiness/INIT-HF-001/questions.md]; lint of candidate 1 still fails answer-unfolded for readiness Q15, Q16, Q17 and Q18 [observed: docs/prd/INIT-HF-001/1.md]; row R8 failed in rounds 1, 2, 3 and 4 [observed: docs/readiness/INIT-HF-001/report.md]; the readiness loop cap is 5 rounds [observed: prayog-skills/delivery-contract.yaml]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Accept: keep this phase as the capabilities whose rows already pass, and move what is not ready to the Later list as a scope-change. Record each failing row as an accepted risk: row R8 because assumption ASM-03 is still open after readiness Q4 closed it refuted, row R12 and row R18 because admin meal create and remove from readiness Q18 is not named on the candidate, and row V5 because readiness Q15, Q16, Q17 and Q18 are not folded. The paper goes on with those risks named | The loop ends, and the gate sees every accepted risk | A refuted kill and unfolded answers stay on the paper, and a scope cut does not close assumption ASM-03 |
| **B** | Extend once: grant one more readiness round so candidate 1 can be revised, fold readiness Q15, Q16, Q17 and Q18, and name the admin meal surface | One more author round can fold the settled answers and the discovered surface | Row R8 has failed in rounds 1, 2, 3 and 4, the candidate was not revised after rounds 3 or 4, and one more round still cannot carry a refuted kill without a replacement |
| **C** | Upstream: reshape the outline. Readiness Q4 closed kill assumption ASM-03 refuted, readiness Q5 chose no replacement, and row R8 has failed in four rounds | The outline can set a new kill, shape or delivery line with the refutation in view, which readiness Q5 already chose | This candidate stops, and later readiness waits on a new outline |
| **D** | Stop: this item cannot be done as scoped. The product-manager may split it | Ends the loop with a named reason | The job of repeating booked meals stays undone, and a split is extra triage |

- raiser: product-manager
- blocks: true
- kind: prd-escalation
- answer: B — Extend once: grant one more readiness round so candidate 1 can be revised, fold readiness Q15, Q16, Q17 and Q18, and name the admin meal surface
- answered-by: owner
- round: 5
- applies-to: 1
- targets: R8, R12, R18, V5

## Q20 — Admin-created meal retention · round 6, 1 of 2

- question: Where are admin-created meals kept, who can see them, how long are they kept, and on what basis?
- scenario: Admin creates a meal (requirement REQ-52: admin creates a meal and sees the meal they created). The subscriber books a meal admin created (requirement REQ-03: a subscriber books a meal admin created for a slot). Kitchen staff see that meal and the slot (requirement REQ-38: kitchen staff open a booked meal and see the meal admin created and the slot). Open question OPQ-04 (open question: where admin-created meals are kept, who sees them, how long, and on what basis) is still open. Spec would otherwise guess the hold, the viewers, and the basis.
- example: Admin-created meals are kept while the meal exists. Admin, the subscriber who books, and kitchen staff see them. Basis: meal fulfilment.
- recommendation: A — Open question OPQ-04's default already names the hold, the viewers who book and prepare the meal, and meal fulfilment as the basis. Keeping a removed meal forever would fight admin meal remove, which readiness Q18 brought in.
- rests-on: Open question OPQ-04 default is kept while the meal exists, seen by admin, the subscriber who books, and kitchen staff, basis meal fulfilment [observed: docs/prd/INIT-HF-001/1.md OPQ-04]; admin creates meals and can remove them [observed: docs/prd/INIT-HF-001/1.md REQ-52, REQ-53]; readiness Q8 said do not delete meal booking records [observed: docs/readiness/INIT-HF-001/questions.md Q8]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Keep admin-created meals while the meal exists. Admin, the subscriber who books, and kitchen staff see them. Basis: meal fulfilment | Matches open question OPQ-04's default, and the actors who already see the meal can keep seeing it | A removed meal drops from the list, so a later audit of that meal name is gone |
| **B** | Keep admin-created meals and never delete them. Admin, the subscriber who books, and kitchen staff see them. Basis: meal fulfilment | Matches readiness Q8: records are not deleted | A removed meal stays after admin removed it |
| **C** | Keep admin-created meals while the meal exists. Admin only sees them. Basis: meal fulfilment | Fewest viewers | The subscriber cannot see the meal they book, and kitchen staff cannot see the meal they prepare |

- raiser: product-manager
- blocks: true
- kind: data-flow
- answer: A — Keep admin-created meals while the meal exists. Admin, the subscriber who books, and kitchen staff see them. Basis: meal fulfilment
- answered-by: owner
- round: 6
- applies-to: 1
- targets: PDC-42

## Q21 — Admin-created meal name · round 6, 2 of 2

- question: How is an admin-created meal name made safe on work item INIT-HF-001?
- scenario: Admin creates a meal (requirement REQ-52: admin creates a meal and sees the meal they created). The subscriber books that meal (requirement REQ-03: a subscriber books a meal admin created for a slot). Kitchen staff see the meal and the slot (requirement REQ-38: kitchen staff open a booked meal and see the meal admin created and the slot). Open question OPQ-05 (open question: how an admin-created meal name is made safe) is still open. Spec would otherwise guess what is rejected when a meal name is stored and shown.
- example: An admin-created meal name is rejected when it is empty or over-long.
- recommendation: A — Open question OPQ-05's default already rejects empty or over-long meal names. Storing a name as entered would leave the subscriber and kitchen staff with a name the product did not check.
- rests-on: Open question OPQ-05 default is reject empty or over-long meal names [observed: docs/prd/INIT-HF-001/1.md OPQ-05]; admin-created meal name handling waits on open question OPQ-05 [observed: docs/prd/INIT-HF-001/1.md nfr]; diet profile, kitchen mark, and delivery mark reject empty or over-long values [observed: docs/prd/INIT-HF-001/1.md PDC-26]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Reject empty or over-long admin-created meal names | Matches open question OPQ-05's default, and matches the length check already used for diet profile, kitchen marks, and delivery marks | Admin must correct an empty or over-long name before the meal is created |
| **B** | Store the admin-created meal name as entered, including empty or over-long | Admin can create a meal without a length check | An empty or over-long name can be stored and shown to the subscriber and kitchen staff |
| **C** | Reject empty admin-created meal names. An over-long name is stored as entered | A meal always has a name | An over-long name can still be shown to the subscriber and kitchen staff |

- raiser: product-manager
- blocks: true
- kind: user-visible
- answer: name should be less than 32 chars and greater than 5
- answered-by: owner
- round: 6
- applies-to: 1
- targets: PDC-43

## Q22 — Readiness loop at the extra round · round 6, 3 of 3

- question: How should work item INIT-HF-001 leave the candidate-1 readiness loop now that round 6 is the extra round and candidate 1 is still handover no?
- scenario: Candidate 1 was revised at commit 5a474e4 and folded readiness Q15, Q16, Q17, and Q18. Round 6 answered Q20 and Q21. Candidate 1 is still handover no: row R8 fails because assumption ASM-03 (assumption: undelivered booked meals stay at or below 30% in the 8 weeks from first release) stays open after readiness Q4 closed it refuted, row R7a fails because sign-in email and password handling is only an engineering decision, and candidate 1 still leaves open question OPQ-04 (open question: where admin-created meals are kept, who sees them, how long, and on what basis) and open question OPQ-05 (open question: how an admin-created meal name is made safe) open after those answers. The facts would send the loop round again. The extra round is spent, so this round asks the owner how to leave the loop. Only the product-manager answers this question, in person.
- example: Round 6 is the extra readiness round. Candidate 1 is handover no: row R8, row R7a, and unfolded Q20 and Q21 still stand. The owner chooses upstream: reshape the outline, because kill assumption ASM-03 was closed refuted and readiness Q5 chose no replacement.
- recommendation: C — Row R8 has failed in rounds 1 through 6, readiness Q4 closed kill assumption ASM-03 refuted, and readiness Q5 already chose no replacement and reshape. Accept cannot close that refuted kill, and extend was already used at readiness Q19.
- rests-on: Candidate 1 is handover no with material FAIL on row R8 and row R7a [observed: docs/prd/INIT-HF-001/1.md]; readiness Q4 closed assumption ASM-03 refuted [observed: docs/readiness/INIT-HF-001/questions.md]; readiness Q5 chose no replacement this round and reshape the outline [observed: docs/readiness/INIT-HF-001/questions.md]; readiness Q19 already granted one extra round [observed: docs/readiness/INIT-HF-001/questions.md]; candidate 1 still leaves OPQ-04 and OPQ-05 open after readiness Q20 and Q21 [observed: docs/prd/INIT-HF-001/1.md]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Accept: keep this phase as the capabilities whose rows already pass, and move what is not ready to the Later list as a scope-change. Record each failing row as an accepted risk: row R8 because assumption ASM-03 is still open after readiness Q4 closed it refuted, row R7a because sign-in email and password handling is only an engineering decision, and row V5 because readiness Q20 and Q21 are not folded. The paper goes on with those risks named | The loop ends, and the gate sees every accepted risk | A refuted kill and unfolded answers stay on the paper, and a scope cut does not close assumption ASM-03 |
| **B** | Extend: grant another readiness round so candidate 1 can be revised | Another author round could fold Q20 and Q21 | The loop was already extended once at readiness Q19, and a second extension is not allowed |
| **C** | Upstream: reshape the outline. Readiness Q4 closed kill assumption ASM-03 refuted, readiness Q5 chose no replacement, and row R8 has failed across these rounds | The outline can set a new kill, shape, or delivery line with the refutation in view, which readiness Q5 already chose | This candidate stops, and later readiness waits on a new outline |
| **D** | Stop: this item cannot be done as scoped. The product-manager may split it | Ends the loop with a named reason | The job of repeating booked meals stays undone, and a split is extra triage |

- raiser: product-manager
- blocks: true
- kind: prd-escalation
- answer: C — Upstream: reshape the outline. Readiness Q4 closed kill assumption ASM-03 refuted, readiness Q5 chose no replacement, and row R8 has failed across these rounds
- answered-by: owner
- round: 6
- applies-to: 1
- targets: R7a, R8, V5

## Q23 — Which candidate to promote · round 7, 1 of 1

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
- round: 7
- applies-to: 1
- targets: E1
