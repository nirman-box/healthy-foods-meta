---
contract-version: 3
skill: write-outline
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: nirman-box/healthy-foods-meta
role: product-manager
lane: pm
act: author
actor: cursor-agent
actor-type: agent
on-behalf-of: ankitv89
contributors: ankit verma
model: grok-4.7
---

# Outline — INIT-HF-001

## job

A subscriber gets healthy meals on a repeating plan without arranging each meal. The brief asked for a delivery app; that app is one shape for this job (Q1, Q9).

## problem

Frequency, cost, and source are unknown (evidence none, Q1). Today people cook, buy, or order meals one at a time (Q1).

## actors

- Subscriber: starts a plan, books, pays, pauses or skips, sets a diet profile, cancels before the cancel timeline (Q3, Q7, Q9, Q13).
- Kitchen staff: see the booked meal, mark it ready or cancelled (Q8 reply, Q10, Q12).
- Delivery person: see the ready meal and drop-off, mark delivered (Q3, Q10, Q12).
- Admin: see every order's status (Q8 reply, Q10).
- Payment gateway: receives payment details (Q11).

## outcome

A subscriber receives booked healthy meals on a repeating plan. Counted as booked meals versus delivered meals (Q4). Programme objective: not stated.

OBJ-01: a booked meal can be marked delivered or not.
OBJ-02: the subscriber can start a repeating plan and pay for it.
OBJ-03: kitchen, delivery, and admin can act on the orders they fulfil.

## non-goals

A nutrition catalog and recommendations are out: the job is receiving booked meals, not browsing foods (Q7).

## success-measure

Count meals booked versus meals delivered. Success: more than 90% delivered. Window: 8 weeks from first release. Count lands in the meal booking record. Guardrail: cancelled booked meals stay under 10% of booked meals in those 8 weeks (Q4, Q5).

## why-now

No trigger (Q2). If nothing ships, a person who wants repeating healthy meals still cooks, buys, or orders each meal; harm is low, to that person.

## kill-assumption

Fails if undelivered booked meals are above 30% in the 8 weeks from first release. Wrong behaviour: booked meals stay booked or ready past their slot and are not delivered. Evidence of the brief's main claim: none (Q14, Q15).

## states

Primary entity: booked meal (Q12, Q13).

- Booked: the subscriber has a meal on the plan for a slot; the subscriber moves it in.
- Ready: kitchen has marked the meal ready; kitchen staff move it in.
- Cancelled: the meal will not be delivered; kitchen staff move it in, or the subscriber moves it in before the cancel timeline (currently 24 hours; the business can change it).
- Delivered: the delivery person has handed the meal over; the delivery person moves it in.

Lifecycle of a booked meal (Q13): create in, change in, retire in, dependency-lost in.

## budget

8 weeks (Q6). No by-when date.

## scope

Intent: a subscriber gets booked healthy meals delivered on a repeating plan (Q7). Settled by Q7, with later additions from Q7's reply, Q8's reply, and Q13's reply.

In: SCP-01 start a repeating healthy-meal plan; SCP-02 book meals against that plan; SCP-03 deliver a booked meal; SCP-04 count meals booked versus delivered; SCP-05 pause or skip; SCP-06 custom diet profiles; SCP-07 pay through a payment gateway; SCP-08 kitchen marks a meal ready or cancelled; SCP-09 admin tracks orders; SCP-10 subscriber cancels before the cancel timeline.

Out: nutrition catalog and recommendations, because the job is receiving booked meals.

Later: none. Pause, skip, and diet profiles were brought into this item (Q7).

## assumptions

- Problem frequency, cost, and source are unknown (evidence none, of: problem).
- Kitchen and delivery roles were inferred from the ask, then confirmed by the PM (Q3, Q8 reply).
- The 24-hour cancel timeline is current and the business can change it (Q13 reply).

## adjacent

None. `docs/prd/` holds no live PRD.

## challenge

| Check | Verdict | Q | Evidence |
|---|---|---|---|
| C1 | asked | Q9 | Job rewritten without the brief's app wording (Q1); shape chosen in Q9 |
| C2 | asked | Q2 | No trigger; harm low if nothing ships |
| C3 | asked | Q9 | Three shapes listed; PM chose the subscriber-kitchen-delivery-admin shape |
| C4 | asked | Q11 | Actors named in Q3; exposures Q10; data flows Q11 |
| C5 | settled | | No live PRD in docs/prd/ |
| C6 | asked | Q15 | Fail if undelivered above 30% in 8 weeks |
| C7 | asked | Q5 | More than 90% of booked meals delivered in 8 weeks |
| C8 | asked | Q12 | Booked, ready, cancelled, delivered; subscriber cancel added in Q13 |
| C9 | asked | Q13 | All four lifecycle stages in |
| C10 | asked | Q6 | Appetite 8 weeks |
| C11 | asked | Q1 | Evidence none; workaround cook, buy, or order one at a time |
| C12 | asked | Q7 | Scope B plus payment; later items brought in |

## questions

### Q1 — Problem evidence · round 1
Asked for job wording and evidence. Recommended A. PM answered A: job is repeating healthy meals; evidence none; workaround cook, buy, or order one at a time.

### Q2 — Why now · round 1
Asked for a trigger. Recommended A. PM answered A: no trigger; harm low.

### Q3 — Actors · round 1
Asked who is affected. Recommended A. PM answered A: subscriber, meal preparer, delivery person.

### Q4 — Success count · round 1
Asked for the success measure. PM answered: measure meals booked versus delivered, then threshold above 90%.

### Q5 — Success window and guardrail · round 1
Asked for window, landing place, guardrail. PM answered: Window: 8 weeks from first release. Count lands in the meal booking record. Guardrail: cancelled booked meals under 10%.

### Q6 — Appetite · round 1
Asked weeks of worth. Recommended A. PM answered A: 8 weeks.

### Q7 — Scope · round 1
Asked in, out, later. Recommended A. PM answered B and add payment gateway: pause, skip, diet profiles, and payment are in.

### Q8 — Shape · round 2
Asked which shape. PM did not pick a letter; added delivery person, kitchen staff to mark ready or cancelled, and admin to track orders.

### Q9 — Shape with those actors · round 2
Asked which shape. Recommended A. PM answered A.

### Q10 — Exposures · round 2
Asked who sees order details. Recommended A. PM answered A.

### Q11 — Data flows · round 2
Asked which data is kept or sent. Recommended A. PM answered A.

### Q12 — States · round 3
Asked meal states and movers. Recommended A. PM answered A.

### Q13 — Lifecycle · round 3
Asked lifecycle stages. Recommended A. PM answered A, and subscriber can cancel before a set timeline, currently 24 hours, business can change it later.

### Q14 — Kill line · round 3
Asked when the shape fails. PM answered: fail if undelivered above 30%.

### Q15 — Kill window and behaviour · round 3
Asked remaining C6 fields. Recommended A. PM answered A.

## manifest

```json
{
  "id": "INIT-HF-001",
  "status": "complete",
  "read": [
    "brief",
    ".prayog/programme.json",
    ".prayog/service-catalog-nirman-box.yaml",
    "prayog-skills/skills/write-outline/SKILL.md",
    "prayog-skills/skills/write-outline/references/challenge.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/objective.md",
    "prayog-skills/references/manifest-core.md",
    "prayog-skills/references/sources.md",
    "prayog-skills/references/ids.md"
  ],
  "jobs": [
    {"name": "repeating-healthy-meals", "actor": "subscriber"}
  ],
  "objective": {
    "outcome": "A subscriber receives booked healthy meals on a repeating plan",
    "measure": "booked meals versus delivered meals",
    "must_hold": [
      {"id": "OBJ-01", "line": "a booked meal can be marked delivered or not"},
      {"id": "OBJ-02", "line": "the subscriber can start a repeating plan and pay for it"},
      {"id": "OBJ-03", "line": "kitchen, delivery, and admin can act on the orders they fulfil"}
    ],
    "first_release_must": ["SCP-01", "SCP-02", "SCP-03", "SCP-04", "SCP-07"],
    "may_flex": ["SCP-05", "SCP-06"],
    "serves": {"programme": "not stated", "jobs": ["repeating-healthy-meals"]}
  },
  "shapes": [
    {"name": "partner-fulfilment-without-subscriber-place", "jobs": ["repeating-healthy-meals"], "verdict": "not-chosen"},
    {"name": "subscriber-kitchen-delivery-admin", "jobs": ["repeating-healthy-meals"], "verdict": "chosen", "q": "Q9", "scope": ["SCP-01", "SCP-02", "SCP-03", "SCP-04", "SCP-05", "SCP-06", "SCP-07", "SCP-08", "SCP-09", "SCP-10"]},
    {"name": "no-build", "jobs": [], "verdict": "not-chosen"}
  ],
  "adjacent": [],
  "exposures": [
    {"what": "booked meal and cancel or ready mark", "who": "kitchen staff", "q": "Q10"},
    {"what": "ready meal and drop-off", "who": "delivery person", "q": "Q10"},
    {"what": "every order's status", "who": "admin", "q": "Q10"}
  ],
  "data_flows": [
    {"data": "payment details", "to": "payment gateway", "who_can_see": "payment gateway and subscriber", "q": "Q11"},
    {"data": "diet profile", "to": "the repeating plan", "who_can_see": "subscriber and kitchen staff", "q": "Q11"},
    {"data": "booked ready cancelled delivered counts", "to": "meal booking record", "who_can_see": "kitchen staff, delivery person, and admin", "q": "Q11"}
  ],
  "problem": {
    "frequency": "unknown",
    "cost": "unknown",
    "source": "not given",
    "evidence": "none",
    "workaround": "people cook, buy, or order meals one at a time",
    "settled_by": "Q1"
  },
  "why_now": {"trigger": "", "settled_by": "Q2"},
  "budget": {"weeks": 8, "q": "Q6"},
  "scope": {
    "intent": "a subscriber gets booked healthy meals delivered on a repeating plan",
    "q": "Q7",
    "in": [
      {"id": "SCP-01", "what": "start a repeating healthy-meal plan", "settled_by": "Q7"},
      {"id": "SCP-02", "what": "book meals against that plan", "settled_by": "Q7"},
      {"id": "SCP-03", "what": "deliver a booked meal", "settled_by": "Q7"},
      {"id": "SCP-04", "what": "count meals booked versus delivered", "settled_by": "Q7"},
      {"id": "SCP-05", "what": "pause or skip a week", "settled_by": "Q7"},
      {"id": "SCP-06", "what": "custom diet profiles", "settled_by": "Q7"},
      {"id": "SCP-07", "what": "pay through a payment gateway", "settled_by": "Q7"},
      {"id": "SCP-08", "what": "kitchen marks a meal ready or cancelled", "settled_by": "Q9"},
      {"id": "SCP-09", "what": "admin tracks orders", "settled_by": "Q9"},
      {"id": "SCP-10", "what": "subscriber cancels before the cancel timeline", "settled_by": "Q13"}
    ],
    "out": [
      {"what": "nutrition catalog and recommendations", "why": "the job is receiving booked meals, not browsing foods", "settled_by": "Q7"}
    ],
    "later": []
  },
  "states": [
    {"name": "booked", "meaning": "the subscriber has a meal on the plan for a slot", "mover": "subscriber", "settled_by": "Q12", "scope": ["SCP-02"]},
    {"name": "ready", "meaning": "kitchen has marked the meal ready", "mover": "kitchen staff", "settled_by": "Q12", "scope": ["SCP-08"]},
    {"name": "cancelled", "meaning": "the meal will not be delivered", "mover": "kitchen staff, or subscriber before the cancel timeline", "settled_by": "Q13", "scope": ["SCP-08", "SCP-10"]},
    {"name": "delivered", "meaning": "the delivery person has handed the meal over", "mover": "delivery person", "settled_by": "Q12", "scope": ["SCP-03"]}
  ],
  "lifecycle": {
    "entity": "booked meal",
    "stages": {
      "create": {"scope": "in", "q": "Q13", "scp": ["SCP-02"]},
      "change": {"scope": "in", "q": "Q13", "scp": ["SCP-05", "SCP-08", "SCP-10"]},
      "retire": {"scope": "in", "q": "Q13", "scp": ["SCP-03", "SCP-08"]},
      "dependency-lost": {"scope": "in", "q": "Q13", "scp": ["SCP-07", "SCP-08"]}
    }
  },
  "thresholds": [
    {"for": "success", "value": "more than 90% of booked meals delivered, 8 weeks from first release, meal booking record", "q": "Q5"},
    {"for": "kill", "value": "undelivered booked meals above 30%, 8 weeks from first release", "behaviour": "booked meals stay booked or ready past their slot and are not delivered", "q": "Q15"},
    {"for": "guardrail", "value": "cancelled booked meals under 10% of booked meals, 8 weeks from first release", "q": "Q5"}
  ],
  "assumptions": [
    {"fact": "problem frequency, cost, and source are unknown", "evidence": "none", "of": "problem"},
    {"fact": "the cancel timeline is currently 24 hours and the business can change it", "evidence": "assumed"}
  ],
  "parked": [],
  "challenge": {
    "C1": {"verdict": "asked", "q": "Q9"},
    "C2": {"verdict": "asked", "q": "Q2"},
    "C3": {"verdict": "asked", "q": "Q9"},
    "C4": {"verdict": "asked", "q": "Q11"},
    "C5": {"verdict": "settled"},
    "C6": {"verdict": "asked", "q": "Q15"},
    "C7": {"verdict": "asked", "q": "Q5"},
    "C8": {"verdict": "asked", "q": "Q12"},
    "C9": {"verdict": "asked", "q": "Q13"},
    "C10": {"verdict": "asked", "q": "Q6"},
    "C11": {"verdict": "asked", "q": "Q1"},
    "C12": {"verdict": "asked", "q": "Q7"}
  },
  "context_gaps": {"1": 3},
  "questions": [
    {
      "id": "Q1",
      "targets": ["C11"],
      "round": 1,
      "context_gap": "facts",
      "question": "What problem evidence and job wording should work item INIT-HF-001 use?",
      "scenario": "The brief is one line naming a delivery app for subscribed healthy meals. Context facts are missing.",
      "example": "Job: a subscriber receives healthy meals on a repeating plan. Frequency: unknown. Cost: unknown. Source: none. Workaround: order or cook each meal separately.",
      "options": [
        {"id": "A", "text": "Job: a person who wants healthy meals on a repeating plan gets those meals without arranging each one. Evidence status none. Workaround: people cook, buy, or order meals one at a time", "pros": "honest evidence gap", "cons": "success rests on unmeasured demand"},
        {"id": "B", "text": "I paste the frequency, cost, source, workaround, and job wording", "pros": "observed evidence", "cons": "waits on numbers the brief lacks"},
        {"id": "C", "text": "Keep the brief's sentence as the job, evidence none, no workaround", "pros": "no rewrite", "cons": "job stays tied to a delivery app"}
      ],
      "recommendation": "A — the brief names a delivery app and gives no counts",
      "rests_on": "the intake ask is one sentence naming a delivery app for subscribed healthy meals [observed: intake ## intake]; the intake context marks facts missing [observed: intake ## context-check]",
      "answer": "A — Job: a person who wants healthy meals on a repeating plan gets those meals without arranging each one. Evidence status none: no frequency, cost, or source. Workaround: people cook, buy, or order meals one at a time",
      "answered_by": "owner"
    },
    {
      "id": "Q2",
      "targets": ["C2"],
      "round": 1,
      "context_gap": "objective",
      "question": "Should work item INIT-HF-001 go on with no why-now trigger, or is there a date or event that makes this the time?",
      "scenario": "The brief names no date, launch, or other occasion.",
      "example": "No trigger. If nothing ships, people who want repeating healthy meals keep arranging each meal themselves.",
      "options": [
        {"id": "A", "text": "Go on with no trigger. Harm is low if nothing ships", "pros": "matches the brief", "cons": "no dated reason this item is first"},
        {"id": "B", "text": "Treat the empty programme as the trigger", "pros": "a programme reason to start", "cons": "a decision is not a trigger"},
        {"id": "C", "text": "I name the date or event", "pros": "a real trigger", "cons": "waits on a fact the brief lacks"}
      ],
      "recommendation": "A — the brief names no date or event",
      "rests_on": "Q1 recorded the job as getting healthy meals on a repeating plan [observed: Q1]; the intake ask names no date or event [observed: intake ## intake]",
      "answer": "A — Go on with no trigger. If nothing ships, a person who wants healthy meals on a repeating plan still cooks, buys, or orders each meal; harm is low, to that person, who still cannot get the repeating plan filled",
      "answered_by": "owner"
    },
    {
      "id": "Q3",
      "targets": ["C4"],
      "round": 1,
      "context_gap": "actors",
      "question": "Who can act on work item INIT-HF-001, and who else can see, change, or be affected by repeating healthy meals?",
      "scenario": "The brief names no actors. Context actors are missing.",
      "example": "Actors: subscriber; meal preparer; delivery person.",
      "options": [
        {"id": "A", "text": "Primary actor: the person who wants repeating healthy meals. Also affected: whoever prepares the meals, and whoever delivers them", "pros": "names the people the job needs", "cons": "kitchen and delivery inferred from the ask"},
        {"id": "B", "text": "Only the person who wants repeating healthy meals", "pros": "one actor", "cons": "preparers and deliverers unnamed"},
        {"id": "C", "text": "I name the actors", "pros": "PM's list", "cons": "waits on names the brief lacks"}
      ],
      "recommendation": "A — repeating meals need a receiver, a preparer, and a deliverer",
      "rests_on": "Q1 recorded the job as getting healthy meals on a repeating plan [observed: Q1]; the intake ask mentions subscribed healthy meals and a delivery app [observed: intake ## intake]",
      "answer": "A — Primary actor: the person who wants repeating healthy meals. Also affected: whoever prepares the meals, and whoever delivers them. The subscriber sees their own plan and meals; preparers and deliverers see the order they must fulfil",
      "answered_by": "owner"
    },
    {
      "id": "Q4",
      "targets": ["C7"],
      "round": 1,
      "question": "What success count, window, landing place, and guardrail should work item INIT-HF-001 use?",
      "scenario": "The brief names no success count.",
      "example": "Success: 20 subscribers receive a planned healthy meal in a week, within 8 weeks.",
      "options": [
        {"id": "A", "text": "Count subscribers who receive at least one planned healthy meal in a week. Success: 20 such subscribers within 8 weeks", "pros": "named outcome", "cons": "proposed numbers"},
        {"id": "B", "text": "Use your number: same count as A", "pros": "proceed with proposed measures", "cons": "thresholds stay proposals"},
        {"id": "C", "text": "I paste the outcome, count, threshold, window, landing place, and guardrail", "pros": "PM measures", "cons": "waits on numbers"}
      ],
      "recommendation": "A — C7 needs a counted outcome and the brief gives none",
      "rests_on": "Q1 recorded the job as getting healthy meals on a repeating plan, evidence none [observed: Q1]; Q3 named the subscriber as the primary actor [observed: Q3]",
      "answer": "Measure it- meals booked vs delivered. Threshold: >90%",
      "answered_by": "owner"
    },
    {
      "id": "Q5",
      "targets": ["C7"],
      "round": 1,
      "question": "For work item INIT-HF-001, over what window is meals booked versus delivered counted, where does the count land, and what guardrail must not get worse?",
      "scenario": "Q4 set meals booked versus delivered above 90%. Window, landing place, and guardrail were still open.",
      "example": "Window: 8 weeks from first release. Count lands in the meal booking record. Guardrail: cancelled booked meals under 10%.",
      "options": [
        {"id": "A", "text": "Window: 8 weeks from first release. Count lands in the meal booking record. Guardrail: cancelled booked meals stay under 10%", "pros": "C7 complete", "cons": "proposed window and guardrail"},
        {"id": "B", "text": "Use your number: same as A", "pros": "proceed", "cons": "proposals remain"},
        {"id": "C", "text": "I paste the window, landing place, and guardrail", "pros": "PM fields", "cons": "waits"}
      ],
      "recommendation": "A — remaining C7 fields as a complete proposal",
      "rests_on": "the PM set success as meals booked versus delivered [observed: Q4]; the PM set the delivery threshold above 90% [observed: the reply \">90%\"]",
      "answer": "Window: 8 weeks from first release. Count lands in the meal booking record. Guardrail: cancelled booked meals under 10%.",
      "answered_by": "owner"
    },
    {
      "id": "Q6",
      "targets": ["C10"],
      "round": 1,
      "question": "How many weeks is work item INIT-HF-001 worth?",
      "scenario": "Appetite is set before a shape is chosen. The brief names no weeks.",
      "example": "8 weeks.",
      "options": [
        {"id": "A", "text": "8 weeks", "pros": "matches the success window", "cons": "may be tight"},
        {"id": "B", "text": "12 weeks", "pros": "more room", "cons": "past the success window"},
        {"id": "C", "text": "I name the whole weeks", "pros": "PM appetite", "cons": "waits"}
      ],
      "recommendation": "A — 8-week appetite matches the 8-week success window",
      "rests_on": "Q5 set the success window at 8 weeks from first release [observed: Q5]",
      "answer": "A — 8 weeks",
      "answered_by": "owner"
    },
    {
      "id": "Q7",
      "targets": ["C12"],
      "round": 1,
      "question": "What is in scope, out of scope, and later for work item INIT-HF-001?",
      "scenario": "The brief names no in, out, or later items.",
      "example": "In: start a plan, book meals, deliver booked meals, count booked versus delivered. Out: nutrition catalog. Later: pause, skip, custom diets.",
      "options": [
        {"id": "A", "text": "In SCP-01 to SCP-04. Out catalog. Later pause, skip, diet profiles", "pros": "standalone first phase", "cons": "pause and diets wait"},
        {"id": "B", "text": "Same in and out as A, and also bring pause, skip, and custom diet profiles into this item", "pros": "fewer waits", "cons": "more in 8 weeks"},
        {"id": "C", "text": "I paste the scope", "pros": "PM scope", "cons": "waits"}
      ],
      "recommendation": "A — first phase useful alone",
      "rests_on": "Q1 recorded the job as getting healthy meals on a repeating plan [observed: Q1]; Q6 set the appetite at 8 weeks [observed: Q6]",
      "answer": "B- add payment gateway as well",
      "answered_by": "owner"
    },
    {
      "id": "Q8",
      "targets": ["C1", "C3"],
      "round": 2,
      "question": "Which shape should work item INIT-HF-001 use for a subscriber to get booked healthy meals on a repeating plan?",
      "scenario": "Shapes listed; scope includes payment, pause, skip, and diet profiles.",
      "example": "Choose the dedicated subscriber place.",
      "options": [
        {"id": "A", "text": "Subscriber uses a dedicated place to start a plan, book, pay, pause or skip, set a diet profile, and see delivery", "pros": "subscriber can act", "cons": "close to the brief's app wording"},
        {"id": "B", "text": "Partner kitchens and riders fulfil a repeating plan without a dedicated subscriber place", "pros": "still delivers meals", "cons": "subscriber actions split"},
        {"id": "C", "text": "no-build", "pros": "no new product", "cons": "job undone"}
      ],
      "recommendation": "A — subscriber can book, pay, and receive meals",
      "rests_on": "Q1 recorded the job as getting healthy meals on a repeating plan [observed: Q1]; Q7 brought pause, skip, diet profiles, and a payment gateway into this item [observed: Q7]",
      "answer": "also add deliery person persona- kitchen staff- to mark food ready/cancelled , admin to keep track of orders",
      "answered_by": "owner"
    },
    {
      "id": "Q9",
      "targets": ["C1", "C3", "C12"],
      "round": 2,
      "question": "Which shape should work item INIT-HF-001 use, now that kitchen staff mark food ready or cancelled, a delivery person delivers, and an admin tracks orders?",
      "scenario": "Q8 added actors but did not pick a shape.",
      "example": "Choose A: subscriber plans and pays; kitchen marks ready or cancelled; delivery person delivers; admin tracks orders.",
      "options": [
        {"id": "A", "text": "Subscriber plans and pays; kitchen marks ready or cancelled; delivery person delivers; admin tracks orders", "pros": "every named actor can act", "cons": "more actors in 8 weeks"},
        {"id": "B", "text": "Partner kitchens and riders fulfil meals; admin tracks orders outside a subscriber place", "pros": "kitchen and admin can work", "cons": "subscriber actions split"},
        {"id": "C", "text": "no-build", "pros": "no new product", "cons": "named actor actions do not exist"}
      ],
      "recommendation": "A — each named actor can act on a booked meal",
      "rests_on": "Q8's reply added delivery person, kitchen staff, and admin [observed: Q8 reply]; Q3 named subscriber, meal preparer, and delivery person [observed: Q3]",
      "answer": "A — Shape: a subscriber starts a plan, books, pays, pauses or skips, and sets a diet profile; kitchen staff mark each booked meal ready or cancelled; a delivery person delivers a ready meal; an admin tracks orders",
      "answered_by": "owner"
    },
    {
      "id": "Q10",
      "targets": ["C4"],
      "round": 2,
      "question": "Which order details may kitchen staff, the delivery person, and the admin see on work item INIT-HF-001?",
      "scenario": "Chosen shape lets kitchen, delivery, and admin see order details they did not enter.",
      "example": "Kitchen sees the meal and marks ready or cancelled. Delivery sees the ready meal and drop-off. Admin sees every order's status.",
      "options": [
        {"id": "A", "text": "Kitchen sees the booked meal; delivery sees ready meal and drop-off; admin sees every order's status", "pros": "each actor can act", "cons": "three groups see order details"},
        {"id": "B", "text": "Kitchen and delivery see orders; admin does not", "pros": "meals still fulfilled", "cons": "admin cannot track orders"},
        {"id": "C", "text": "Only admin sees every order", "pros": "fewer viewers", "cons": "kitchen and delivery cannot act from the order"}
      ],
      "recommendation": "A — each named actor can do the action Q9 named",
      "rests_on": "Q9 chose the shape where kitchen marks ready or cancelled, delivery delivers, and admin tracks orders [observed: Q9]",
      "answer": "A — Kitchen staff see the booked meal and can mark it ready or cancelled. The delivery person sees the ready meal and the drop-off. The admin sees every order's status",
      "answered_by": "owner"
    },
    {
      "id": "Q11",
      "targets": ["C4"],
      "round": 2,
      "question": "Which data may work item INIT-HF-001 keep or send beyond the subscriber's request?",
      "scenario": "Payment, diet profile, and meal booking record leave or outlast one request.",
      "example": "Keep payment to the gateway, keep the diet profile for kitchen, keep the meal booking record for the delivery count.",
      "options": [
        {"id": "A", "text": "Keep payment to the gateway, diet profile on the plan, and the meal booking record", "pros": "payment, diet, and count work", "cons": "data stays beyond one request"},
        {"id": "B", "text": "Keep payment and booking record; do not keep a diet profile", "pros": "payment and count work", "cons": "diet profiles cannot shape meals"},
        {"id": "C", "text": "Keep only the meal booking record", "pros": "least data", "cons": "payment gateway unused"}
      ],
      "recommendation": "A — Q7 put payment and diet profiles in this item",
      "rests_on": "Q7 added a payment gateway and custom diet profiles [observed: Q7]; Q5 set the count landing in the meal booking record [observed: Q5]",
      "answer": "A — Keep all three: payment details go to the payment gateway, seen by the gateway and the subscriber; the diet profile is kept on the plan, seen by the subscriber and kitchen staff who prepare the meal; the meal booking record is kept, seen by kitchen, delivery, and admin",
      "answered_by": "owner"
    },
    {
      "id": "Q12",
      "targets": ["C8"],
      "round": 3,
      "question": "What does each state of a booked meal mean on work item INIT-HF-001, and who moves it in and out?",
      "scenario": "The brief names no states.",
      "example": "Booked by subscriber. Ready by kitchen. Cancelled by kitchen. Delivered by delivery person.",
      "options": [
        {"id": "A", "text": "Booked by subscriber; ready by kitchen; cancelled by kitchen; delivered by delivery person", "pros": "matches named actions", "cons": "subscriber cancel not a mover"},
        {"id": "B", "text": "Same as A, and subscriber can also cancel", "pros": "subscriber can stop a meal", "cons": "kitchen not the only cancel mover"},
        {"id": "C", "text": "I paste each state's meaning and mover", "pros": "PM states", "cons": "waits"}
      ],
      "recommendation": "A — kitchen marks ready or cancelled as the PM named",
      "rests_on": "Q8's reply said kitchen staff mark food ready or cancelled [observed: Q8 reply]; Q9 chose delivery by the delivery person [observed: Q9]",
      "answer": "A — Booked: the subscriber has a meal on the plan for a slot; the subscriber moves it in. Ready: kitchen has marked the meal ready; kitchen staff move it in. Cancelled: the meal will not be delivered; kitchen staff move it in. Delivered: the delivery person has handed the meal over; the delivery person moves it in",
      "answered_by": "owner"
    },
    {
      "id": "Q13",
      "targets": ["C8", "C9", "C12"],
      "round": 3,
      "question": "Which lifecycle stages of a booked meal are in scope for work item INIT-HF-001?",
      "scenario": "Create, change, retire, and dependency-lost each need in, out, or n/a.",
      "example": "Create, change, retire, and dependency-lost are all in for a booked meal.",
      "options": [
        {"id": "A", "text": "Create, change, retire, and dependency-lost all in", "pros": "every stage the shape touches", "cons": "four stages in 8 weeks"},
        {"id": "B", "text": "Create, change, retire in; dependency-lost out", "pros": "smaller first release", "cons": "failed payment has no named end"},
        {"id": "C", "text": "Create and retire in; change and dependency-lost out", "pros": "smallest lifecycle", "cons": "kitchen cannot mark ready or cancelled"}
      ],
      "recommendation": "A — kitchen marks and pause or skip are already in this item",
      "rests_on": "Q12 set booked, ready, cancelled, and delivered [observed: Q12]; Q7 brought pause or skip into this item [observed: Q7]",
      "answer": "A, subscriber can also cancel before a set timeline-currently 24 hours, business can change it later",
      "answered_by": "owner"
    },
    {
      "id": "Q14",
      "targets": ["C6"],
      "round": 3,
      "question": "When does the chosen shape for work item INIT-HF-001 fail, besides nobody using it?",
      "scenario": "Success is more than 90% delivered in 8 weeks. Evidence of the brief is none.",
      "example": "Fails if 90% or fewer booked meals are delivered in 8 weeks.",
      "options": [
        {"id": "A", "text": "Fails if 90% or fewer booked meals are delivered in 8 weeks", "pros": "same count as success", "cons": "no observed demand"},
        {"id": "B", "text": "Use your number: same as A", "pros": "proceed", "cons": "proposal remains"},
        {"id": "C", "text": "I paste the fail threshold", "pros": "PM kill line", "cons": "waits"}
      ],
      "recommendation": "A — kill uses the success count failing",
      "rests_on": "success is more than 90% of booked meals delivered in 8 weeks [observed: Q4, Q5, and the reply \">90%\"]; Q1 set problem evidence as none [observed: Q1]",
      "answer": "fail if undelivered ? 30% ? >",
      "answered_by": "owner"
    },
    {
      "id": "Q15",
      "targets": ["C6"],
      "round": 3,
      "question": "For work item INIT-HF-001, over what window does undelivered above 30% kill the shape, what does the shape do wrong, and what is the evidence status?",
      "scenario": "Q14 replies read as fail if undelivered above 30%. Window, wrong behaviour, and evidence were still open.",
      "example": "Window: 8 weeks from first release. Wrong behaviour: booked meals stay undelivered past their slot. Evidence: none.",
      "options": [
        {"id": "A", "text": "Window 8 weeks; wrong behaviour undelivered past slot; evidence none", "pros": "C6 complete", "cons": "kill looser than success"},
        {"id": "B", "text": "Use your number: same as A", "pros": "proceed", "cons": "window stays a proposal"},
        {"id": "C", "text": "I paste window, wrong behaviour, and evidence", "pros": "PM fields", "cons": "waits"}
      ],
      "recommendation": "A — remaining C6 fields follow the 8-week success window",
      "rests_on": "the PM set fail if undelivered above 30% [observed: Q14 replies]; success is more than 90% of booked meals delivered in 8 weeks [observed: Q4, Q5]",
      "answer": "A — Window: 8 weeks from first release. Wrong behaviour: booked meals stay booked or ready past their slot and are not delivered. Evidence: none",
      "answered_by": "owner"
    }
  ],
  "handoff": {"stage": "write-outline", "outcome": "pass"}
}
```
