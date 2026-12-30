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
on-behalf-of: Cursor Agent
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
- Admin: see every order's status (Q8 reply, Q10); create and remove meals (readiness Q18, carried).
- Each actor signs in with email before acting (readiness Q1, carried).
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

Fails if 90% or fewer booked meals are delivered in the 8 weeks from first release. Wrong behaviour: booked meals stay booked or ready past their slot and are not delivered. Evidence of the brief's main claim: none (Q38). Readiness Q4 refuted the earlier line that failed if undelivered booked meals were above 30%; Q5 chose reshape; this reshape keeps the chosen shape and replaces the kill.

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

Intent: a subscriber gets booked healthy meals delivered on a repeating plan (Q7, Q40). Settled by Q7, with later additions from Q7's reply, Q8's reply, and Q13's reply. After promoted readiness, the owner kept this phase as scoped, including SCP-05 and SCP-06 (Q40).

In: SCP-01 start a repeating healthy-meal plan; SCP-02 book meals against that plan; SCP-03 deliver a booked meal; SCP-04 count meals booked versus delivered; SCP-05 pause or skip; SCP-06 custom diet profiles; SCP-07 pay through a payment gateway; SCP-08 kitchen marks a meal ready or cancelled; SCP-09 admin tracks orders; SCP-10 subscriber cancels before the cancel timeline; SCP-11 actor sign-in with email; SCP-12 subscriber sets drop-off address and location pin; SCP-13 admin creates and removes meals, with transfer confirmation.

Out: nutrition catalog and recommendations, because the job is receiving booked meals.

Later: none. Pause, skip, and diet profiles stay in this phase (Q7, Q40).

## assumptions

- Problem frequency, cost, and source are unknown (evidence none, of: problem).
- Kitchen and delivery roles were inferred from the ask, then confirmed by the PM (Q3, Q8 reply).
- The 24-hour cancel timeline is current and the business can change it (Q13 reply).

## adjacent

None. `docs/prd/` holds this item's live PRD and no other live PRD.

## challenge

| Check | Verdict | Q | Evidence |
|---|---|---|---|
| C1 | asked | Q9 | Job rewritten without the brief's app wording (Q1); shape chosen in Q9 |
| C2 | asked | Q2 | No trigger; harm low if nothing ships |
| C3 | asked | Q9 | Three shapes listed; PM chose the subscriber-kitchen-delivery-admin shape |
| C4 | asked | Q11 | Actors named in Q3; exposures Q10; data flows Q11 |
| C5 | settled | | No other live PRD in docs/prd/ |
| C6 | asked | Q38 | Fail if 90% or fewer booked meals delivered in 8 weeks |
| C7 | asked | Q5 | More than 90% of booked meals delivered in 8 weeks |
| C8 | asked | Q12 | Booked, ready, cancelled, delivered; subscriber cancel added in Q13 |
| C9 | asked | Q13 | All four lifecycle stages in |
| C10 | asked | Q6 | Appetite 8 weeks |
| C11 | asked | Q1 | Evidence none; workaround cook, buy, or order one at a time |
| C12 | asked | Q40 | Scope B plus payment; later items brought in; owner kept SCP-05 and SCP-06 in this phase |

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

### Q16 — Carried readiness Q1 (Actor sign-in) · round 4
Carried from readiness Q1; not asked again. Answer: each user signin in- subscriber can sign up- use email sign up for now- future- social login+mobile number. kitchen and delivery users can login- but user addition is done through admi screen. admin also needs to sign up- first logged in user is automatically be given admin access

### Q17 — Carried readiness Q2 (Drop-off address) · round 4
Carried from readiness Q2; not asked again. Answer: drop off using maps navigation- subscriber sets address and location pin- same is visible to delivery person

### Q18 — Carried readiness Q3 (Meal identity) · round 4
Carried from readiness Q3; not asked again. Answer: kitchen staff should see the meal- so thy are able to check and confirm the correct meal is delivered- also they should see the slot-

### Q19 — Carried readiness Q4 (Kill line on undelivered meals) · round 4
Carried from readiness Q4; not asked again. Answer: refute

### Q20 — Carried readiness Q5 (Replacement after the kill) · round 4
Carried from readiness Q5; not asked again. Answer: C — No replacement this round: keep the refuted kill, and reshape the outline

### Q21 — Carried readiness Q6 (Payment details retention) · round 4
Carried from readiness Q6; not asked again. Answer: payments details stay in application and management of payment at payment gateway is managed by the gateway provider- admin should be able to track payments- subscriptions and tag them to users so that it can audit, and provide support as required.

### Q22 — Carried readiness Q7 (Diet profile retention) · round 4
Carried from readiness Q7; not asked again. Answer: A — Keep the diet profile while the plan exists; seen by the subscriber and kitchen staff; basis: meal preparation

### Q23 — Carried readiness Q8 (Meal booking record retention) · round 4
Carried from readiness Q8; not asked again. Answer: don't delete any records- this is a continuing business- only dashboard can do the slicing to show metics to admin

### Q24 — Carried readiness Q9 (Untrusted input handling) · round 4
Carried from readiness Q9; not asked again. Answer: B — Apply A to diet profile, kitchen mark, and delivery mark; drop-off address and pin must be present before the delivery person sees them; payment details stay in the application and are never shown raw

### Q25 — Carried readiness Q10 (Wait bound) · round 4
Carried from readiness Q10; not asked again. Answer: B- payment gateway- 5 mins

### Q26 — Carried readiness Q11 (Message wording) · round 4
Carried from readiness Q11; not asked again. Answer: B — Use the defaults, and change message MSG-11 to name the wait: still working, stay on this step, a save mark or read can take up to 60 seconds, a pay can take up to 5 minutes

### Q27 — Carried readiness Q12 (Problem evidence unknown) · round 4
Carried from readiness Q12; not asked again. Answer: A — Confirmed: problem frequency, cost, and source are unknown; no count, cost, or source is available for this item

### Q28 — Carried readiness Q13 (Cancel timeline) · round 4
Carried from readiness Q13; not asked again. Answer: the expectation is that is a configuration set by admin- default - 24 hrs

### Q29 — Carried readiness Q14 (Subscriber notices) · round 4
Carried from readiness Q14; not asked again. Answer: share the meal lifecycle to the subscriber-

### Q30 — Carried readiness Q15 (Who names the meal) · round 4
Carried from readiness Q15; not asked again. Answer: meals are pre set by admin- he creates the meals in the admin portal- new meals are added and exisitng ones can be removed aswell. In case of removal the meal plan needs transfer confirmation to new meal plan by the admin

### Q31 — Carried readiness Q16 (Sign-in email and password) · round 4
Carried from readiness Q16; not asked again. Answer: this is engineering decision and well teken in design phase- not a product call-

### Q32 — Carried readiness Q17 (Sign-in email retention) · round 4
Carried from readiness Q17; not asked again. Answer: A — Keep sign-in email on the account while the account exists. That actor and admin see it. Basis: sign-in

### Q33 — Carried readiness Q18 (Admin meal create and remove) · round 4
Carried from readiness Q18; not asked again. Answer: C — Bring in: admin creates meals in the admin portal, can add new meals and remove existing ones. If a meal is removed, admin confirms transfer of the meal plan to a new meal plan

### Q34 — Carried readiness Q19 (Readiness loop at the cap) · round 4
Carried from readiness Q19; not asked again. Answer: B — Extend once: grant one more readiness round so candidate 1 can be revised, fold readiness Q15, Q16, Q17 and Q18, and name the admin meal surface

### Q35 — Carried readiness Q20 (Admin-created meal retention) · round 4
Carried from readiness Q20; not asked again. Answer: A — Keep admin-created meals while the meal exists. Admin, the subscriber who books, and kitchen staff see them. Basis: meal fulfilment

### Q36 — Carried readiness Q21 (Admin-created meal name) · round 4
Carried from readiness Q21; not asked again. Answer: name should be less than 32 chars and greater than 5

### Q37 — Carried readiness Q22 (Readiness loop at the extra round) · round 4
Carried from readiness Q22; not asked again. Answer: C — Upstream: reshape the outline. Readiness Q4 closed kill assumption ASM-03 refuted, readiness Q5 chose no replacement, and row R8 has failed across these rounds

### Q38 — Replacement kill after reshape · round 4
Asked which kill replaces the refuted 30% undelivered line. Recommended A. Acting PM answer: A — Keep the subscriber-kitchen-delivery-admin shape and delivery in this phase. Replace the refuted kill: the shape fails if 90% or fewer booked meals are delivered in the 8 weeks from first release. Wrong behaviour: booked meals stay booked or ready past their slot and are not delivered. Evidence: none.

### Q39 — Carried readiness Q23 (Which candidate to promote) · round 5
Carried from readiness Q23; not asked again. Answer: A — Promote candidate 1: the subscriber-kitchen-delivery-admin shape that meets the outline objective

### Q40 — Keep this phase as scoped · round 5
Reshape after promoted readiness. Carried from decisions Q1. Packet Q1 owner answer recorded; not asked again. Answer: A — Keep this phase as scoped: scope item SCP-01 through scope item SCP-13 stay in, including pause, skip, and custom diet profiles. Kill stays: fail if 90% or fewer booked meals are delivered in 8 weeks.

## manifest

```json
{
  "id": "INIT-HF-001",
  "status": "complete",
  "read": [
    "brief",
    ".prayog/programme.json",
    ".prayog/service-catalog-nirman-box.yaml",
    "docs/readiness/INIT-HF-001/questions.md",
    "prayog-skills/skills/write-outline/SKILL.md",
    "prayog-skills/skills/write-outline/references/challenge.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/objective.md",
    "prayog-skills/references/manifest-core.md",
    "prayog-skills/references/sources.md",
    "prayog-skills/references/ids.md",
    "docs/prd/INIT-HF-001.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/references/prompt-architecture.md"
  ],
  "jobs": [
    {
      "name": "repeating-healthy-meals",
      "actor": "subscriber"
    }
  ],
  "objective": {
    "outcome": "A subscriber receives booked healthy meals on a repeating plan",
    "measure": "booked meals versus delivered meals",
    "must_hold": [
      {
        "id": "OBJ-01",
        "line": "a booked meal can be marked delivered or not"
      },
      {
        "id": "OBJ-02",
        "line": "the subscriber can start a repeating plan and pay for it"
      },
      {
        "id": "OBJ-03",
        "line": "kitchen, delivery, and admin can act on the orders they fulfil"
      }
    ],
    "first_release_must": [
      "SCP-01",
      "SCP-02",
      "SCP-03",
      "SCP-04",
      "SCP-07",
      "SCP-11",
      "SCP-12",
      "SCP-13"
    ],
    "may_flex": [
      "SCP-05",
      "SCP-06"
    ],
    "serves": {
      "programme": "not stated",
      "jobs": [
        "repeating-healthy-meals"
      ]
    }
  },
  "shapes": [
    {
      "name": "partner-fulfilment-without-subscriber-place",
      "jobs": [
        "repeating-healthy-meals"
      ],
      "verdict": "not-chosen"
    },
    {
      "name": "subscriber-kitchen-delivery-admin",
      "jobs": [
        "repeating-healthy-meals"
      ],
      "verdict": "chosen",
      "q": "Q9",
      "scope": [
        "SCP-01",
        "SCP-02",
        "SCP-03",
        "SCP-04",
        "SCP-05",
        "SCP-06",
        "SCP-07",
        "SCP-08",
        "SCP-09",
        "SCP-10",
        "SCP-11",
        "SCP-12",
        "SCP-13"
      ]
    },
    {
      "name": "no-build",
      "jobs": [],
      "verdict": "not-chosen"
    }
  ],
  "adjacent": [],
  "exposures": [
    {
      "what": "booked meal and cancel or ready mark",
      "who": "kitchen staff",
      "q": "Q10"
    },
    {
      "what": "ready meal and drop-off",
      "who": "delivery person",
      "q": "Q10"
    },
    {
      "what": "every order's status",
      "who": "admin",
      "q": "Q10"
    },
    {
      "what": "diet profile",
      "who": "kitchen staff",
      "q": "Q22"
    },
    {
      "what": "payments and subscriptions tagged to users",
      "who": "admin",
      "q": "Q21"
    },
    {
      "what": "meal admin created",
      "who": "subscriber and kitchen staff",
      "q": "Q33"
    }
  ],
  "data_flows": [
    {
      "data": "payment details",
      "to": "the application",
      "who_can_see": "admin; Razorpay manages payment at the gateway",
      "q": "Q21"
    },
    {
      "data": "diet profile",
      "to": "the repeating plan",
      "who_can_see": "subscriber and kitchen staff",
      "q": "Q11"
    },
    {
      "data": "booked ready cancelled delivered counts",
      "to": "meal booking record",
      "who_can_see": "kitchen staff, delivery person, and admin",
      "q": "Q11"
    },
    {
      "data": "drop-off address and location pin",
      "to": "the booked meal",
      "who_can_see": "subscriber and delivery person",
      "q": "Q17"
    },
    {
      "data": "sign-in email",
      "to": "the account",
      "who_can_see": "that actor and admin",
      "q": "Q32"
    },
    {
      "data": "admin-created meals",
      "to": "the meal list",
      "who_can_see": "admin, the subscriber who books, and kitchen staff",
      "q": "Q35"
    },
    {
      "data": "subscriptions tagged to users",
      "to": "the application",
      "who_can_see": "admin",
      "q": "Q21"
    }
  ],
  "problem": {
    "frequency": "unknown",
    "cost": "unknown",
    "source": "not given",
    "evidence": "none",
    "workaround": "people cook, buy, or order meals one at a time",
    "settled_by": "Q1"
  },
  "why_now": {
    "trigger": "",
    "settled_by": "Q2"
  },
  "budget": {
    "weeks": 8,
    "q": "Q6"
  },
  "scope": {
    "intent": "a subscriber gets booked healthy meals delivered on a repeating plan",
    "q": "Q40",
    "in": [
      {
        "id": "SCP-01",
        "what": "start a repeating healthy-meal plan",
        "settled_by": "Q7"
      },
      {
        "id": "SCP-02",
        "what": "book meals against that plan",
        "settled_by": "Q7"
      },
      {
        "id": "SCP-03",
        "what": "deliver a booked meal",
        "settled_by": "Q7"
      },
      {
        "id": "SCP-04",
        "what": "count meals booked versus delivered",
        "settled_by": "Q7"
      },
      {
        "id": "SCP-05",
        "what": "pause or skip a week",
        "settled_by": "Q40"
      },
      {
        "id": "SCP-06",
        "what": "custom diet profiles",
        "settled_by": "Q40"
      },
      {
        "id": "SCP-07",
        "what": "pay through a payment gateway",
        "settled_by": "Q7"
      },
      {
        "id": "SCP-08",
        "what": "kitchen marks a meal ready or cancelled",
        "settled_by": "Q9"
      },
      {
        "id": "SCP-09",
        "what": "admin tracks orders",
        "settled_by": "Q9"
      },
      {
        "id": "SCP-10",
        "what": "subscriber cancels before the cancel timeline",
        "settled_by": "Q13"
      },
      {
        "id": "SCP-11",
        "what": "actor sign-in with email",
        "settled_by": "Q16"
      },
      {
        "id": "SCP-12",
        "what": "subscriber sets drop-off address and location pin",
        "settled_by": "Q17"
      },
      {
        "id": "SCP-13",
        "what": "admin creates and removes meals, with transfer confirmation",
        "settled_by": "Q33"
      }
    ],
    "out": [
      {
        "what": "nutrition catalog and recommendations",
        "why": "the job is receiving booked meals, not browsing foods",
        "settled_by": "Q7"
      }
    ],
    "later": []
  },
  "states": [
    {
      "name": "booked",
      "meaning": "the subscriber has a meal on the plan for a slot",
      "mover": "subscriber",
      "settled_by": "Q12",
      "scope": [
        "SCP-02"
      ]
    },
    {
      "name": "ready",
      "meaning": "kitchen has marked the meal ready",
      "mover": "kitchen staff",
      "settled_by": "Q12",
      "scope": [
        "SCP-08"
      ]
    },
    {
      "name": "cancelled",
      "meaning": "the meal will not be delivered",
      "mover": "kitchen staff, or subscriber before the cancel timeline",
      "settled_by": "Q13",
      "scope": [
        "SCP-08",
        "SCP-10"
      ]
    },
    {
      "name": "delivered",
      "meaning": "the delivery person has handed the meal over",
      "mover": "delivery person",
      "settled_by": "Q12",
      "scope": [
        "SCP-03"
      ]
    }
  ],
  "lifecycle": {
    "entity": "booked meal",
    "stages": {
      "create": {
        "scope": "in",
        "q": "Q13",
        "scp": [
          "SCP-02"
        ]
      },
      "change": {
        "scope": "in",
        "q": "Q13",
        "scp": [
          "SCP-05",
          "SCP-08",
          "SCP-10"
        ]
      },
      "retire": {
        "scope": "in",
        "q": "Q13",
        "scp": [
          "SCP-03",
          "SCP-08"
        ]
      },
      "dependency-lost": {
        "scope": "in",
        "q": "Q13",
        "scp": [
          "SCP-07",
          "SCP-08"
        ]
      }
    }
  },
  "thresholds": [
    {
      "for": "success",
      "value": "more than 90% of booked meals delivered, 8 weeks from first release, meal booking record",
      "q": "Q5"
    },
    {
      "for": "kill",
      "value": "90% or fewer booked meals delivered, 8 weeks from first release",
      "behaviour": "booked meals stay booked or ready past their slot and are not delivered",
      "q": "Q38"
    },
    {
      "for": "guardrail",
      "value": "cancelled booked meals under 10% of booked meals, 8 weeks from first release",
      "q": "Q5"
    }
  ],
  "assumptions": [
    {
      "fact": "problem frequency, cost, and source are unknown",
      "evidence": "none",
      "of": "problem"
    },
    {
      "fact": "the cancel timeline is currently 24 hours and the business can change it",
      "evidence": "assumed"
    }
  ],
  "parked": [],
  "challenge": {
    "C1": {
      "verdict": "asked",
      "q": "Q9"
    },
    "C2": {
      "verdict": "asked",
      "q": "Q2"
    },
    "C3": {
      "verdict": "asked",
      "q": "Q9"
    },
    "C4": {
      "verdict": "asked",
      "q": "Q11"
    },
    "C5": {
      "verdict": "settled"
    },
    "C6": {
      "verdict": "asked",
      "q": "Q38"
    },
    "C7": {
      "verdict": "asked",
      "q": "Q5"
    },
    "C8": {
      "verdict": "asked",
      "q": "Q12"
    },
    "C9": {
      "verdict": "asked",
      "q": "Q13"
    },
    "C10": {
      "verdict": "asked",
      "q": "Q6"
    },
    "C11": {
      "verdict": "asked",
      "q": "Q1"
    },
    "C12": {
      "verdict": "asked",
      "q": "Q40"
    }
  },
  "context_gaps": {
    "1": 3
  },
  "questions": [
    {
      "id": "Q1",
      "targets": [
        "C11"
      ],
      "round": 1,
      "context_gap": "facts",
      "question": "What problem evidence and job wording should work item INIT-HF-001 use?",
      "scenario": "The brief is one line naming a delivery app for subscribed healthy meals. Context facts are missing.",
      "example": "Job: a subscriber receives healthy meals on a repeating plan. Frequency: unknown. Cost: unknown. Source: none. Workaround: order or cook each meal separately.",
      "options": [
        {
          "id": "A",
          "text": "Job: a person who wants healthy meals on a repeating plan gets those meals without arranging each one. Evidence status none. Workaround: people cook, buy, or order meals one at a time",
          "pros": "honest evidence gap",
          "cons": "success rests on unmeasured demand"
        },
        {
          "id": "B",
          "text": "I paste the frequency, cost, source, workaround, and job wording",
          "pros": "observed evidence",
          "cons": "waits on numbers the brief lacks"
        },
        {
          "id": "C",
          "text": "Keep the brief's sentence as the job, evidence none, no workaround",
          "pros": "no rewrite",
          "cons": "job stays tied to a delivery app"
        }
      ],
      "recommendation": "A — the brief names a delivery app and gives no counts",
      "rests_on": "the intake ask is one sentence naming a delivery app for subscribed healthy meals [observed: intake ## intake]; the intake context marks facts missing [observed: intake ## context-check]",
      "answer": "A — Job: a person who wants healthy meals on a repeating plan gets those meals without arranging each one. Evidence status none: no frequency, cost, or source. Workaround: people cook, buy, or order meals one at a time",
      "answered_by": "owner"
    },
    {
      "id": "Q2",
      "targets": [
        "C2"
      ],
      "round": 1,
      "context_gap": "objective",
      "question": "Should work item INIT-HF-001 go on with no why-now trigger, or is there a date or event that makes this the time?",
      "scenario": "The brief names no date, launch, or other occasion.",
      "example": "No trigger. If nothing ships, people who want repeating healthy meals keep arranging each meal themselves.",
      "options": [
        {
          "id": "A",
          "text": "Go on with no trigger. Harm is low if nothing ships",
          "pros": "matches the brief",
          "cons": "no dated reason this item is first"
        },
        {
          "id": "B",
          "text": "Treat the empty programme as the trigger",
          "pros": "a programme reason to start",
          "cons": "a decision is not a trigger"
        },
        {
          "id": "C",
          "text": "I name the date or event",
          "pros": "a real trigger",
          "cons": "waits on a fact the brief lacks"
        }
      ],
      "recommendation": "A — the brief names no date or event",
      "rests_on": "Q1 recorded the job as getting healthy meals on a repeating plan [observed: Q1]; the intake ask names no date or event [observed: intake ## intake]",
      "answer": "A — Go on with no trigger. If nothing ships, a person who wants healthy meals on a repeating plan still cooks, buys, or orders each meal; harm is low, to that person, who still cannot get the repeating plan filled",
      "answered_by": "owner"
    },
    {
      "id": "Q3",
      "targets": [
        "C4"
      ],
      "round": 1,
      "context_gap": "actors",
      "question": "Who can act on work item INIT-HF-001, and who else can see, change, or be affected by repeating healthy meals?",
      "scenario": "The brief names no actors. Context actors are missing.",
      "example": "Actors: subscriber; meal preparer; delivery person.",
      "options": [
        {
          "id": "A",
          "text": "Primary actor: the person who wants repeating healthy meals. Also affected: whoever prepares the meals, and whoever delivers them",
          "pros": "names the people the job needs",
          "cons": "kitchen and delivery inferred from the ask"
        },
        {
          "id": "B",
          "text": "Only the person who wants repeating healthy meals",
          "pros": "one actor",
          "cons": "preparers and deliverers unnamed"
        },
        {
          "id": "C",
          "text": "I name the actors",
          "pros": "PM's list",
          "cons": "waits on names the brief lacks"
        }
      ],
      "recommendation": "A — repeating meals need a receiver, a preparer, and a deliverer",
      "rests_on": "Q1 recorded the job as getting healthy meals on a repeating plan [observed: Q1]; the intake ask mentions subscribed healthy meals and a delivery app [observed: intake ## intake]",
      "answer": "A — Primary actor: the person who wants repeating healthy meals. Also affected: whoever prepares the meals, and whoever delivers them. The subscriber sees their own plan and meals; preparers and deliverers see the order they must fulfil",
      "answered_by": "owner"
    },
    {
      "id": "Q4",
      "targets": [
        "C7"
      ],
      "round": 1,
      "question": "What success count, window, landing place, and guardrail should work item INIT-HF-001 use?",
      "scenario": "The brief names no success count.",
      "example": "Success: 20 subscribers receive a planned healthy meal in a week, within 8 weeks.",
      "options": [
        {
          "id": "A",
          "text": "Count subscribers who receive at least one planned healthy meal in a week. Success: 20 such subscribers within 8 weeks",
          "pros": "named outcome",
          "cons": "proposed numbers"
        },
        {
          "id": "B",
          "text": "Use your number: same count as A",
          "pros": "proceed with proposed measures",
          "cons": "thresholds stay proposals"
        },
        {
          "id": "C",
          "text": "I paste the outcome, count, threshold, window, landing place, and guardrail",
          "pros": "PM measures",
          "cons": "waits on numbers"
        }
      ],
      "recommendation": "A — C7 needs a counted outcome and the brief gives none",
      "rests_on": "Q1 recorded the job as getting healthy meals on a repeating plan, evidence none [observed: Q1]; Q3 named the subscriber as the primary actor [observed: Q3]",
      "answer": "Measure it- meals booked vs delivered. Threshold: >90%",
      "answered_by": "owner"
    },
    {
      "id": "Q5",
      "targets": [
        "C7"
      ],
      "round": 1,
      "question": "For work item INIT-HF-001, over what window is meals booked versus delivered counted, where does the count land, and what guardrail must not get worse?",
      "scenario": "Q4 set meals booked versus delivered above 90%. Window, landing place, and guardrail were still open.",
      "example": "Window: 8 weeks from first release. Count lands in the meal booking record. Guardrail: cancelled booked meals under 10%.",
      "options": [
        {
          "id": "A",
          "text": "Window: 8 weeks from first release. Count lands in the meal booking record. Guardrail: cancelled booked meals stay under 10%",
          "pros": "C7 complete",
          "cons": "proposed window and guardrail"
        },
        {
          "id": "B",
          "text": "Use your number: same as A",
          "pros": "proceed",
          "cons": "proposals remain"
        },
        {
          "id": "C",
          "text": "I paste the window, landing place, and guardrail",
          "pros": "PM fields",
          "cons": "waits"
        }
      ],
      "recommendation": "A — remaining C7 fields as a complete proposal",
      "rests_on": "the PM set success as meals booked versus delivered [observed: Q4]; the PM set the delivery threshold above 90% [observed: the reply \">90%\"]",
      "answer": "Window: 8 weeks from first release. Count lands in the meal booking record. Guardrail: cancelled booked meals under 10%.",
      "answered_by": "owner"
    },
    {
      "id": "Q6",
      "targets": [
        "C10"
      ],
      "round": 1,
      "question": "How many weeks is work item INIT-HF-001 worth?",
      "scenario": "Appetite is set before a shape is chosen. The brief names no weeks.",
      "example": "8 weeks.",
      "options": [
        {
          "id": "A",
          "text": "8 weeks",
          "pros": "matches the success window",
          "cons": "may be tight"
        },
        {
          "id": "B",
          "text": "12 weeks",
          "pros": "more room",
          "cons": "past the success window"
        },
        {
          "id": "C",
          "text": "I name the whole weeks",
          "pros": "PM appetite",
          "cons": "waits"
        }
      ],
      "recommendation": "A — 8-week appetite matches the 8-week success window",
      "rests_on": "Q5 set the success window at 8 weeks from first release [observed: Q5]",
      "answer": "A — 8 weeks",
      "answered_by": "owner"
    },
    {
      "id": "Q7",
      "targets": [
        "C12"
      ],
      "round": 1,
      "question": "What is in scope, out of scope, and later for work item INIT-HF-001?",
      "scenario": "The brief names no in, out, or later items.",
      "example": "In: start a plan, book meals, deliver booked meals, count booked versus delivered. Out: nutrition catalog. Later: pause, skip, custom diets.",
      "options": [
        {
          "id": "A",
          "text": "In SCP-01 to SCP-04. Out catalog. Later pause, skip, diet profiles",
          "pros": "standalone first phase",
          "cons": "pause and diets wait"
        },
        {
          "id": "B",
          "text": "Same in and out as A, and also bring pause, skip, and custom diet profiles into this item",
          "pros": "fewer waits",
          "cons": "more in 8 weeks"
        },
        {
          "id": "C",
          "text": "I paste the scope",
          "pros": "PM scope",
          "cons": "waits"
        }
      ],
      "recommendation": "A — first phase useful alone",
      "rests_on": "Q1 recorded the job as getting healthy meals on a repeating plan [observed: Q1]; Q6 set the appetite at 8 weeks [observed: Q6]",
      "answer": "B- add payment gateway as well",
      "answered_by": "owner"
    },
    {
      "id": "Q8",
      "targets": [
        "C1",
        "C3"
      ],
      "round": 2,
      "question": "Which shape should work item INIT-HF-001 use for a subscriber to get booked healthy meals on a repeating plan?",
      "scenario": "Shapes listed; scope includes payment, pause, skip, and diet profiles.",
      "example": "Choose the dedicated subscriber place.",
      "options": [
        {
          "id": "A",
          "text": "Subscriber uses a dedicated place to start a plan, book, pay, pause or skip, set a diet profile, and see delivery",
          "pros": "subscriber can act",
          "cons": "close to the brief's app wording"
        },
        {
          "id": "B",
          "text": "Partner kitchens and riders fulfil a repeating plan without a dedicated subscriber place",
          "pros": "still delivers meals",
          "cons": "subscriber actions split"
        },
        {
          "id": "C",
          "text": "no-build",
          "pros": "no new product",
          "cons": "job undone"
        }
      ],
      "recommendation": "A — subscriber can book, pay, and receive meals",
      "rests_on": "Q1 recorded the job as getting healthy meals on a repeating plan [observed: Q1]; Q7 brought pause, skip, diet profiles, and a payment gateway into this item [observed: Q7]",
      "answer": "also add deliery person persona- kitchen staff- to mark food ready/cancelled , admin to keep track of orders",
      "answered_by": "owner"
    },
    {
      "id": "Q9",
      "targets": [
        "C1",
        "C3",
        "C12"
      ],
      "round": 2,
      "question": "Which shape should work item INIT-HF-001 use, now that kitchen staff mark food ready or cancelled, a delivery person delivers, and an admin tracks orders?",
      "scenario": "Q8 added actors but did not pick a shape.",
      "example": "Choose A: subscriber plans and pays; kitchen marks ready or cancelled; delivery person delivers; admin tracks orders.",
      "options": [
        {
          "id": "A",
          "text": "Subscriber plans and pays; kitchen marks ready or cancelled; delivery person delivers; admin tracks orders",
          "pros": "every named actor can act",
          "cons": "more actors in 8 weeks"
        },
        {
          "id": "B",
          "text": "Partner kitchens and riders fulfil meals; admin tracks orders outside a subscriber place",
          "pros": "kitchen and admin can work",
          "cons": "subscriber actions split"
        },
        {
          "id": "C",
          "text": "no-build",
          "pros": "no new product",
          "cons": "named actor actions do not exist"
        }
      ],
      "recommendation": "A — each named actor can act on a booked meal",
      "rests_on": "Q8's reply added delivery person, kitchen staff, and admin [observed: Q8 reply]; Q3 named subscriber, meal preparer, and delivery person [observed: Q3]",
      "answer": "A — Shape: a subscriber starts a plan, books, pays, pauses or skips, and sets a diet profile; kitchen staff mark each booked meal ready or cancelled; a delivery person delivers a ready meal; an admin tracks orders",
      "answered_by": "owner"
    },
    {
      "id": "Q10",
      "targets": [
        "C4"
      ],
      "round": 2,
      "question": "Which order details may kitchen staff, the delivery person, and the admin see on work item INIT-HF-001?",
      "scenario": "Chosen shape lets kitchen, delivery, and admin see order details they did not enter.",
      "example": "Kitchen sees the meal and marks ready or cancelled. Delivery sees the ready meal and drop-off. Admin sees every order's status.",
      "options": [
        {
          "id": "A",
          "text": "Kitchen sees the booked meal; delivery sees ready meal and drop-off; admin sees every order's status",
          "pros": "each actor can act",
          "cons": "three groups see order details"
        },
        {
          "id": "B",
          "text": "Kitchen and delivery see orders; admin does not",
          "pros": "meals still fulfilled",
          "cons": "admin cannot track orders"
        },
        {
          "id": "C",
          "text": "Only admin sees every order",
          "pros": "fewer viewers",
          "cons": "kitchen and delivery cannot act from the order"
        }
      ],
      "recommendation": "A — each named actor can do the action Q9 named",
      "rests_on": "Q9 chose the shape where kitchen marks ready or cancelled, delivery delivers, and admin tracks orders [observed: Q9]",
      "answer": "A — Kitchen staff see the booked meal and can mark it ready or cancelled. The delivery person sees the ready meal and the drop-off. The admin sees every order's status",
      "answered_by": "owner"
    },
    {
      "id": "Q11",
      "targets": [
        "C4"
      ],
      "round": 2,
      "question": "Which data may work item INIT-HF-001 keep or send beyond the subscriber's request?",
      "scenario": "Payment, diet profile, and meal booking record leave or outlast one request.",
      "example": "Keep payment to the gateway, keep the diet profile for kitchen, keep the meal booking record for the delivery count.",
      "options": [
        {
          "id": "A",
          "text": "Keep payment to the gateway, diet profile on the plan, and the meal booking record",
          "pros": "payment, diet, and count work",
          "cons": "data stays beyond one request"
        },
        {
          "id": "B",
          "text": "Keep payment and booking record; do not keep a diet profile",
          "pros": "payment and count work",
          "cons": "diet profiles cannot shape meals"
        },
        {
          "id": "C",
          "text": "Keep only the meal booking record",
          "pros": "least data",
          "cons": "payment gateway unused"
        }
      ],
      "recommendation": "A — Q7 put payment and diet profiles in this item",
      "rests_on": "Q7 added a payment gateway and custom diet profiles [observed: Q7]; Q5 set the count landing in the meal booking record [observed: Q5]",
      "answer": "A — Keep all three: payment details go to the payment gateway, seen by the gateway and the subscriber; the diet profile is kept on the plan, seen by the subscriber and kitchen staff who prepare the meal; the meal booking record is kept, seen by kitchen, delivery, and admin",
      "answered_by": "owner"
    },
    {
      "id": "Q12",
      "targets": [
        "C8"
      ],
      "round": 3,
      "question": "What does each state of a booked meal mean on work item INIT-HF-001, and who moves it in and out?",
      "scenario": "The brief names no states.",
      "example": "Booked by subscriber. Ready by kitchen. Cancelled by kitchen. Delivered by delivery person.",
      "options": [
        {
          "id": "A",
          "text": "Booked by subscriber; ready by kitchen; cancelled by kitchen; delivered by delivery person",
          "pros": "matches named actions",
          "cons": "subscriber cancel not a mover"
        },
        {
          "id": "B",
          "text": "Same as A, and subscriber can also cancel",
          "pros": "subscriber can stop a meal",
          "cons": "kitchen not the only cancel mover"
        },
        {
          "id": "C",
          "text": "I paste each state's meaning and mover",
          "pros": "PM states",
          "cons": "waits"
        }
      ],
      "recommendation": "A — kitchen marks ready or cancelled as the PM named",
      "rests_on": "Q8's reply said kitchen staff mark food ready or cancelled [observed: Q8 reply]; Q9 chose delivery by the delivery person [observed: Q9]",
      "answer": "A — Booked: the subscriber has a meal on the plan for a slot; the subscriber moves it in. Ready: kitchen has marked the meal ready; kitchen staff move it in. Cancelled: the meal will not be delivered; kitchen staff move it in. Delivered: the delivery person has handed the meal over; the delivery person moves it in",
      "answered_by": "owner"
    },
    {
      "id": "Q13",
      "targets": [
        "C8",
        "C9",
        "C12"
      ],
      "round": 3,
      "question": "Which lifecycle stages of a booked meal are in scope for work item INIT-HF-001?",
      "scenario": "Create, change, retire, and dependency-lost each need in, out, or n/a.",
      "example": "Create, change, retire, and dependency-lost are all in for a booked meal.",
      "options": [
        {
          "id": "A",
          "text": "Create, change, retire, and dependency-lost all in",
          "pros": "every stage the shape touches",
          "cons": "four stages in 8 weeks"
        },
        {
          "id": "B",
          "text": "Create, change, retire in; dependency-lost out",
          "pros": "smaller first release",
          "cons": "failed payment has no named end"
        },
        {
          "id": "C",
          "text": "Create and retire in; change and dependency-lost out",
          "pros": "smallest lifecycle",
          "cons": "kitchen cannot mark ready or cancelled"
        }
      ],
      "recommendation": "A — kitchen marks and pause or skip are already in this item",
      "rests_on": "Q12 set booked, ready, cancelled, and delivered [observed: Q12]; Q7 brought pause or skip into this item [observed: Q7]",
      "answer": "A, subscriber can also cancel before a set timeline-currently 24 hours, business can change it later",
      "answered_by": "owner"
    },
    {
      "id": "Q14",
      "targets": [
        "C6"
      ],
      "round": 3,
      "question": "When does the chosen shape for work item INIT-HF-001 fail, besides nobody using it?",
      "scenario": "Success is more than 90% delivered in 8 weeks. Evidence of the brief is none.",
      "example": "Fails if 90% or fewer booked meals are delivered in 8 weeks.",
      "options": [
        {
          "id": "A",
          "text": "Fails if 90% or fewer booked meals are delivered in 8 weeks",
          "pros": "same count as success",
          "cons": "no observed demand"
        },
        {
          "id": "B",
          "text": "Use your number: same as A",
          "pros": "proceed",
          "cons": "proposal remains"
        },
        {
          "id": "C",
          "text": "I paste the fail threshold",
          "pros": "PM kill line",
          "cons": "waits"
        }
      ],
      "recommendation": "A — kill uses the success count failing",
      "rests_on": "success is more than 90% of booked meals delivered in 8 weeks [observed: Q4, Q5, and the reply \">90%\"]; Q1 set problem evidence as none [observed: Q1]",
      "answer": "fail if undelivered ? 30% ? >",
      "answered_by": "owner"
    },
    {
      "id": "Q15",
      "targets": [
        "C6"
      ],
      "round": 3,
      "question": "For work item INIT-HF-001, over what window does undelivered above 30% kill the shape, what does the shape do wrong, and what is the evidence status?",
      "scenario": "Q14 replies read as fail if undelivered above 30%. Window, wrong behaviour, and evidence were still open.",
      "example": "Window: 8 weeks from first release. Wrong behaviour: booked meals stay undelivered past their slot. Evidence: none.",
      "options": [
        {
          "id": "A",
          "text": "Window 8 weeks; wrong behaviour undelivered past slot; evidence none",
          "pros": "C6 complete",
          "cons": "kill looser than success"
        },
        {
          "id": "B",
          "text": "Use your number: same as A",
          "pros": "proceed",
          "cons": "window stays a proposal"
        },
        {
          "id": "C",
          "text": "I paste window, wrong behaviour, and evidence",
          "pros": "PM fields",
          "cons": "waits"
        }
      ],
      "recommendation": "A — remaining C6 fields follow the 8-week success window",
      "rests_on": "the PM set fail if undelivered above 30% [observed: Q14 replies]; success is more than 90% of booked meals delivered in 8 weeks [observed: Q4, Q5]",
      "answer": "A — Window: 8 weeks from first release. Wrong behaviour: booked meals stay booked or ready past their slot and are not delivered. Evidence: none",
      "answered_by": "owner"
    },
    {
      "id": "Q16",
      "targets": [
        "C12",
        "C4"
      ],
      "round": 4,
      "question": "Should actor sign-in be cut from this item, left later, or brought in so each actor signs in before they act?",
      "scenario": "A subscriber starts a plan, kitchen staff mark a meal, a delivery person marks delivered, and admin opens every order. Candidate 1 refuses another actor’s action (requirement REQ-17, requirement REQ-28, requirement REQ-29, requirement REQ-30, requirement REQ-31, requirement REQ-32) but never says how the product knows who is acting. Spec would otherwise guess whether those refusals can hold in this phase.",
      "example": "Actor sign-in is in this item: each actor signs in before they act. Someone who is not the subscriber, kitchen staff, the delivery person, or admin is refused and sees message MSG-10.",
      "options": [
        {
          "id": "A",
          "text": "Cut: this item does not add actor sign-in; each actor still acts, and unauthorized attempts are refused only as requirement REQ-17 and requirement REQ-28 through requirement REQ-32 already say",
          "pros": "Keeps the 8-week phase on plan, book, pay, kitchen, delivery, and admin",
          "cons": "Spec still has to guess how the product knows the subscriber from kitchen, delivery, or admin"
        },
        {
          "id": "B",
          "text": "Later: actor sign-in waits for a later phase; this phase uses the same refusals without a named sign-in",
          "pros": "Same first-phase size as a cut, and sign-in is named for later",
          "cons": "This phase still cannot tell one actor from another when a meal is marked or an order list is opened"
        },
        {
          "id": "C",
          "text": "Bring in: each actor signs in before they act; a person who is not that actor still sees message MSG-10",
          "pros": "Kitchen, delivery, admin, and the subscriber can act as themselves, which the chosen shape already requires",
          "cons": "Adds a surface the outline did not list, inside the 8-week appetite"
        }
      ],
      "recommendation": "C — The chosen shape has four people acting on the same orders, and the candidate already refuses the wrong actor. Without sign-in, spec would guess how those refusals work. Cut or later would leave that guess in this phase.",
      "rests_on": "Candidate 1 lists actor sign-in as discovered surface [observed: docs/prd/INIT-HF-001/1.md]; unauthorized plan, book, pay, kitchen, delivery, and admin actions are refused with message MSG-10 [observed: docs/prd/INIT-HF-001/1.md REQ-17, REQ-28–REQ-32]; the outline names subscriber, kitchen staff, delivery person, and admin, and does not name sign-in [observed: docs/outline/INIT-HF-001.md ## actors]",
      "answer": "each user signin in- subscriber can sign up- use email sign up for now- future- social login+mobile number. kitchen and delivery users can login- but user addition is done through admi screen. admin also needs to sign up- first logged in user is automatically be given admin access",
      "answered_by": "owner",
      "carried_from": "readiness Q1"
    },
    {
      "id": "Q17",
      "targets": [
        "C12",
        "C4"
      ],
      "round": 4,
      "question": "Should drop-off address capture be cut from this item, left later, or brought in so the subscriber sets a drop-off the delivery person sees?",
      "scenario": "Journey JRN-04 has the delivery person open ready meals and see the ready meal and the drop-off. Outline Q10 already lets the delivery person see the drop-off, but candidate 1 never says how that drop-off is captured. Spec would otherwise guess where the address comes from.",
      "example": "Drop-off address capture is in this item: the subscriber sets a drop-off, and the delivery person sees that drop-off with the ready meal.",
      "options": [
        {
          "id": "A",
          "text": "Cut: this item does not capture a drop-off; the delivery person still sees the ready meal, and handover has no address in this phase",
          "pros": "Keeps the 8-week phase on plan, book, pay, kitchen, delivery marks, and admin",
          "cons": "The delivery person cannot fulfil outline Q10’s drop-off, and a booked meal has nowhere named to go"
        },
        {
          "id": "B",
          "text": "Later: drop-off capture waits for a later phase; this phase delivers without a captured address",
          "pros": "Same first-phase size as a cut, and drop-off is named for later",
          "cons": "This phase still cannot show the delivery person the drop-off the outline already granted"
        },
        {
          "id": "C",
          "text": "Bring in: the subscriber sets a drop-off, and the delivery person sees that drop-off with the ready meal",
          "pros": "Delivery can act on the exposure outline Q10 already decided",
          "cons": "Adds address capture the outline did not list, inside the 8-week appetite"
        }
      ],
      "recommendation": "C — Outline Q10 already lets the delivery person see the drop-off, and journey JRN-04 already shows it. Without capture, spec would guess the address. Cut or later would leave delivery without the drop-off this shape already uses.",
      "rests_on": "Candidate 1 lists drop-off address capture as discovered surface [observed: docs/prd/INIT-HF-001/1.md]; the delivery person sees the ready meal and drop-off on journey JRN-04 [observed: docs/prd/INIT-HF-001/1.md JRN-04]; outline Q10 lets the delivery person see the ready meal and drop-off [observed: docs/outline/INIT-HF-001.md Q10]; the outline in-scope list does not name drop-off capture [observed: docs/outline/INIT-HF-001.md ## scope]",
      "answer": "drop off using maps navigation- subscriber sets address and location pin- same is visible to delivery person",
      "answered_by": "owner",
      "carried_from": "readiness Q2"
    },
    {
      "id": "Q18",
      "targets": [
        "C12"
      ],
      "round": 4,
      "question": "Should a meal identity for each booked slot be cut from this item, left later, or brought in so a booked meal names the meal, without a nutrition catalog?",
      "scenario": "A subscriber books a meal for a slot, and kitchen staff see the booked meal and mark it ready or cancelled. Candidate 1 never says what meal was booked. A nutrition catalog is already out of scope. Spec would otherwise guess what kitchen prepares and what the subscriber booked.",
      "example": "Meal identity is in this item: a booked meal names the meal for that slot, without a nutrition catalog. Kitchen staff see that meal name when they mark it ready or cancelled.",
      "options": [
        {
          "id": "A",
          "text": "Cut: this item does not name the meal on a booked slot; a booking is only a slot, and kitchen marks that slot ready or cancelled",
          "pros": "Keeps the 8-week phase smaller, and stays clear of the catalog that is already out",
          "cons": "Kitchen cannot tell which meal to prepare, and the subscriber cannot see what they booked"
        },
        {
          "id": "B",
          "text": "Later: meal identity waits for a later phase; this phase books a slot without naming the meal",
          "pros": "Same first-phase size as a cut, and meal identity is named for later",
          "cons": "This phase still leaves kitchen and the subscriber without the meal the booking is for"
        },
        {
          "id": "C",
          "text": "Bring in: a booked meal names the meal, without a nutrition catalog",
          "pros": "Kitchen can prepare the booked meal, and the subscriber can see what they booked",
          "cons": "Adds a meal name the outline did not list, inside the 8-week appetite"
        }
      ],
      "recommendation": "C — Kitchen marks a booked meal ready, and the subscriber books a meal for a slot. Without a meal name, spec would guess what was booked. Cut or later would leave this phase booking a slot with no meal to prepare.",
      "rests_on": "Candidate 1 lists meal identity for a booked slot as discovered surface [observed: docs/prd/INIT-HF-001/1.md]; a subscriber books a meal for a slot [observed: docs/prd/INIT-HF-001/1.md REQ-03]; kitchen staff see the booked meal and mark it ready or cancelled [observed: docs/prd/INIT-HF-001/1.md REQ-08]; a nutrition catalog and recommendations are out of scope [observed: docs/outline/INIT-HF-001.md ## non-goals]",
      "answer": "kitchen staff should see the meal- so thy are able to check and confirm the correct meal is delivered- also they should see the slot-",
      "answered_by": "owner",
      "carried_from": "readiness Q3"
    },
    {
      "id": "Q19",
      "targets": [
        "C6"
      ],
      "round": 4,
      "question": "Should assumption ASM-03 — undelivered booked meals stay at or below 30% in the 8 weeks from first release — be confirmed, or treated as already refuted?",
      "scenario": "The outline set the kill line: the shape fails if undelivered booked meals are above 30% in those 8 weeks. Candidate 1 records this as evidence none, so it is asked as a fact the product-manager can close. If it is already known to fail, this is a reshape now, not after later rounds.",
      "example": "ASM-03 is refuted: undelivered booked meals will be above 30% in the 8 weeks from first release. Booked meals stay booked or ready past their slot and are not delivered.",
      "options": [
        {
          "id": "A",
          "text": "Confirmed: undelivered booked meals stay at or below 30% in the 8 weeks from first release",
          "pros": "The chosen shape stays, and the kill line stays as the outline set it",
          "cons": "Nothing in this run shows that rate; the 8 weeks of use have not happened"
        },
        {
          "id": "B",
          "text": "Refuted: undelivered booked meals will be above 30% in those 8 weeks; booked meals stay booked or ready past their slot and are not delivered",
          "pros": "Stops this shape before more rounds rest on a kill that is already false",
          "cons": "The item leaves this candidate unless a replacement shape or scope is decided this round"
        }
      ],
      "recommendation": "A — Nothing in this run shows the undelivered rate is already above 30%. Confirming keeps the outline kill line; refuting it now needs a replacement in this round or a reshape.",
      "rests_on": "Assumption ASM-03 is the open kill assumption, evidence none, shown false by undelivered booked meals above 30% in the 8 weeks from first release [observed: docs/prd/INIT-HF-001/1.md ASM-03]; the outline kill line is undelivered booked meals above 30% in those 8 weeks, wrong behaviour that booked meals stay booked or ready past their slot and are not delivered [observed: docs/outline/INIT-HF-001.md ## kill-assumption]; problem evidence of the brief is none [observed: docs/outline/INIT-HF-001.md ## problem]",
      "answer": "refute",
      "answered_by": "owner",
      "carried_from": "readiness Q4"
    },
    {
      "id": "Q20",
      "targets": [
        "C6"
      ],
      "round": 4,
      "question": "Now that assumption ASM-03 is refuted, which replacement should this item take: a different shape, a scope cut of delivery, or no replacement so the outline is reshaped?",
      "scenario": "The chosen shape is subscriber plans and pays, kitchen marks ready or cancelled, a delivery person delivers, and admin tracks orders. That shape rested on undelivered booked meals staying at or below 30%. You closed that kill as refuted. A replacement decided here lets the candidate be revised; no replacement sends the item back to reshape the outline.",
      "example": "ASM-03 is replaced by a shape change: partner kitchens and riders fulfil a repeating plan without a dedicated subscriber place; admin tracks orders. The subscriber-kitchen-delivery-admin shape is not this item’s shape.",
      "options": [
        {
          "id": "A",
          "text": "Shape: partner kitchens and riders fulfil a repeating plan without a dedicated subscriber place; admin still tracks orders",
          "pros": "Uses a shape the outline already considered, and does not rest on the refuted subscriber-place delivery kill",
          "cons": "Subscriber actions split, and partner riders can still leave meals undelivered"
        },
        {
          "id": "B",
          "text": "Scope-change: cut delivery of a booked meal from this phase; the subscriber still starts a plan, books, and pays, and kitchen still marks ready or cancelled",
          "pros": "Removes the delivery path the refuted kill named",
          "cons": "Scope item SCP-03 is a first-release must, and the objective is that a subscriber receives booked meals"
        },
        {
          "id": "C",
          "text": "No replacement this round: keep the refuted kill, and reshape the outline",
          "pros": "The outline can set a new kill, shape, or delivery line with the refutation in view",
          "cons": "This candidate stops, and later readiness rounds wait on a new outline"
        }
      ],
      "recommendation": "C — The refuted kill is the outline’s own fail line for the chosen shape, and delivery is a first-release must. Partner fulfilment was already not chosen, and cutting delivery would drop a must-hold of this item. Reshape lets the outline set the replacement.",
      "rests_on": "Assumption ASM-03 is closed refuted in this round [observed: Q4]; the chosen shape is subscriber plans and pays, kitchen marks ready or cancelled, delivery person delivers, admin tracks orders [observed: docs/outline/INIT-HF-001.md Q9]; scope item SCP-03 deliver a booked meal is in first_release_must [observed: docs/prd/INIT-HF-001/1.md objective]; partner fulfilment without a subscriber place was not chosen [observed: docs/outline/INIT-HF-001.md shapes]",
      "answer": "C — No replacement this round: keep the refuted kill, and reshape the outline",
      "answered_by": "owner",
      "carried_from": "readiness Q5"
    },
    {
      "id": "Q21",
      "targets": [
        "C4"
      ],
      "round": 4,
      "question": "How long are payment details kept, who can see them, and on what basis?",
      "scenario": "A subscriber pays for the plan, and payment details go to the payment gateway. Candidate 1 leaves retention and basis open. Spec would otherwise guess how long those details stay and why they are held.",
      "example": "Payment details go to the payment gateway, seen by the payment gateway and the subscriber. They are kept only for the pay attempt. Basis: payment.",
      "options": [
        {
          "id": "A",
          "text": "Keep payment details only for the pay attempt; seen by the payment gateway and the subscriber; basis: payment",
          "pros": "Matches the pay step, and details do not outlast the attempt",
          "cons": "A failed or partial pay has no later record of the details on the plan"
        },
        {
          "id": "B",
          "text": "Keep payment details while the plan exists; seen by the payment gateway and the subscriber; basis: payment",
          "pros": "A later pay retry can reuse what was held",
          "cons": "Payment details stay after the attempt, which the pay step does not need"
        },
        {
          "id": "C",
          "text": "Keep payment details through the 8-week success window; seen by the payment gateway, the subscriber, and admin; basis: payment",
          "pros": "Admin can inspect a pay mismatch during the success window",
          "cons": "Admin was not named as a viewer of payment details, and the details outlast the attempt"
        }
      ],
      "recommendation": "A — Payment details are forwarded for the pay attempt, and the candidate already limits who sees them to the gateway and the subscriber. Keeping them only for that attempt is the default. A longer hold adds viewers or time the pay step does not need.",
      "rests_on": "Payment details retention and basis were open on candidate 1 [observed: docs/prd/INIT-HF-001/1.md]; payment details go to the payment gateway, seen by the payment gateway and the subscriber [observed: docs/prd/INIT-HF-001/1.md nfr]; outline Q11 keeps payment details to the payment gateway, seen by the gateway and the subscriber [observed: docs/outline/INIT-HF-001.md Q11]",
      "answer": "payments details stay in application and management of payment at payment gateway is managed by the gateway provider- admin should be able to track payments- subscriptions and tag them to users so that it can audit, and provide support as required.",
      "answered_by": "owner",
      "carried_from": "readiness Q6"
    },
    {
      "id": "Q22",
      "targets": [
        "C4"
      ],
      "round": 4,
      "question": "How long is the diet profile kept, who can see it, and on what basis?",
      "scenario": "A subscriber sets a diet profile on the repeating plan, and kitchen staff see it to prepare the meal. Candidate 1 leaves retention and basis open. Spec would otherwise guess how long the diet profile stays and why it is held.",
      "example": "The diet profile is kept on the repeating plan, seen by the subscriber and kitchen staff. It is kept while the plan exists. Basis: meal preparation.",
      "options": [
        {
          "id": "A",
          "text": "Keep the diet profile while the plan exists; seen by the subscriber and kitchen staff; basis: meal preparation",
          "pros": "Kitchen can prepare meals for as long as the plan runs",
          "cons": "The diet profile stays after a pause, until the plan itself ends"
        },
        {
          "id": "B",
          "text": "Keep the diet profile only for the current booked meal; seen by the subscriber and kitchen staff; basis: meal preparation",
          "pros": "Least hold of personal diet data",
          "cons": "Kitchen cannot use the profile on the next booked meal of the same plan"
        },
        {
          "id": "C",
          "text": "Keep the diet profile through the 8-week success window; seen by the subscriber, kitchen staff, and admin; basis: meal preparation",
          "pros": "Admin can support a diet complaint during the success window",
          "cons": "Admin was not named as a viewer of the diet profile"
        }
      ],
      "recommendation": "A — The diet profile shapes meals on the repeating plan, and kitchen staff already see it. Keeping it while the plan exists is the default. A shorter hold would drop the profile between meals; adding admin as a viewer is not in the outline data flow.",
      "rests_on": "Diet profile retention and basis were open on candidate 1 [observed: docs/prd/INIT-HF-001/1.md]; the diet profile is kept on the repeating plan, seen by the subscriber and kitchen staff [observed: docs/prd/INIT-HF-001/1.md nfr]; outline Q11 keeps the diet profile on the plan, seen by the subscriber and kitchen staff [observed: docs/outline/INIT-HF-001.md Q11]",
      "answer": "A — Keep the diet profile while the plan exists; seen by the subscriber and kitchen staff; basis: meal preparation",
      "answered_by": "owner",
      "carried_from": "readiness Q7"
    },
    {
      "id": "Q23",
      "targets": [
        "C4"
      ],
      "round": 4,
      "question": "How long is the meal booking record kept, who can see it, and on what basis?",
      "scenario": "Booked, ready, cancelled, and delivered counts land on the meal booking record. Kitchen staff, the delivery person, and admin see those counts. Candidate 1 leaves retention and basis open. Spec would otherwise guess how long the record stays and why it is held.",
      "example": "The meal booking record holds booked, ready, cancelled, and delivered counts, seen by kitchen staff, the delivery person, and admin. It is kept through the 8-week success window. Basis: booked-versus-delivered count.",
      "options": [
        {
          "id": "A",
          "text": "Keep the meal booking record through the 8-week success window; seen by kitchen staff, the delivery person, and admin; basis: booked-versus-delivered count",
          "pros": "The success measure and guardrail can be counted for the full window",
          "cons": "The record ends when the 8-week window ends, so later audit of older meals is gone"
        },
        {
          "id": "B",
          "text": "Keep the meal booking record while the plan exists; seen by kitchen staff, the delivery person, and admin; basis: booked-versus-delivered count",
          "pros": "A plan that runs past 8 weeks still has its meal history",
          "cons": "The hold is longer than the success window the outline set"
        },
        {
          "id": "C",
          "text": "Keep the meal booking record only until the meal is delivered or cancelled; seen by kitchen staff, the delivery person, and admin; basis: booked-versus-delivered count",
          "pros": "Least hold of order data",
          "cons": "The 8-week success count and cancelled-meal guardrail cannot be measured"
        }
      ],
      "recommendation": "A — Success and the guardrail are counted over 8 weeks from first release, and the count lands in the meal booking record. Keeping the record through that window is the default. A shorter hold would drop the measure; a longer hold is more than the outline window needs.",
      "rests_on": "Meal booking record retention and basis were open on candidate 1 [observed: docs/prd/INIT-HF-001/1.md]; booked, ready, cancelled, and delivered counts are kept on the meal booking record, seen by kitchen staff, delivery person, and admin [observed: docs/prd/INIT-HF-001/1.md nfr]; the success window is 8 weeks from first release and the count lands in the meal booking record [observed: docs/outline/INIT-HF-001.md ## success-measure]",
      "answer": "don't delete any records- this is a continuing business- only dashboard can do the slicing to show metics to admin",
      "answered_by": "owner",
      "carried_from": "readiness Q8"
    },
    {
      "id": "Q24",
      "targets": [
        "C4"
      ],
      "round": 4,
      "question": "How is each untrusted input made safe: diet profile, payment details, drop-off, kitchen ready or cancelled mark, and delivery delivered mark?",
      "scenario": "Those inputs are stored, forwarded, or shown back. Candidate 1 leaves handling open. Spec would otherwise guess what is rejected, what is stored, and whether raw payment details are shown. The inputs can take different handling, so one option may accept the default for some and not others.",
      "example": "Diet profile, payment details, drop-off, kitchen marks, and delivery marks reject empty or over-long values. Raw payment details are not rendered. Drop-off address and pin must be present before the delivery person sees them.",
      "options": [
        {
          "id": "A",
          "text": "For every listed input: reject empty or over-long values; do not render raw payment details",
          "pros": "One handling rule covers diet, pay, drop-off, and marks",
          "cons": "Drop-off pin and diet text may need a tighter check than length alone"
        },
        {
          "id": "B",
          "text": "Apply A to diet profile, kitchen mark, and delivery mark; drop-off address and pin must be present before the delivery person sees them; payment details stay in the application and are never shown raw",
          "pros": "Matches Q2 drop-off and Q6 payment hold, and still hides raw payment details",
          "cons": "More rules for spec to carry than a single default"
        },
        {
          "id": "C",
          "text": "Apply A only to kitchen and delivery marks; diet profile, payment details, and drop-off are stored as entered",
          "pros": "Marks stay constrained",
          "cons": "Diet text, payment details, and drop-off can be empty, over-long, or shown raw"
        }
      ],
      "recommendation": "B — Q2 brought in address and pin, and Q6 keeps payment details in the application. Those two inputs need more than a shared length check. Marks and the diet profile can still use the default length check.",
      "rests_on": "Untrusted input handling was open on candidate 1 [observed: docs/prd/INIT-HF-001/1.md]; untrusted inputs are diet profile, payment details, drop-off, kitchen marks, and delivery marks [observed: docs/prd/INIT-HF-001/1.md nfr]; Q2 brought in subscriber address and location pin shown to the delivery person [observed: Q2]; Q6 keeps payment details in the application [observed: Q6]",
      "answer": "B — Apply A to diet profile, kitchen mark, and delivery mark; drop-off address and pin must be present before the delivery person sees them; payment details stay in the application and are never shown raw",
      "answered_by": "owner",
      "carried_from": "readiness Q9"
    },
    {
      "id": "Q25",
      "targets": [
        "C4"
      ],
      "round": 4,
      "question": "After what wait does a save, pay, mark, or read become failure?",
      "scenario": "A subscriber, kitchen staff, the delivery person, or admin waits on a save, pay, mark, or read. Candidate 1 shows message MSG-11 until the wait bound, then message MSG-12 or message MSG-06. The bound was still open. Spec would otherwise guess the duration. The bound must be a duration.",
      "example": "A save, pay, mark, or read shows message MSG-11 while it is in flight. After 30 seconds it becomes failure: message MSG-12, or message MSG-06 if payment is still unpaid.",
      "options": [
        {
          "id": "A",
          "text": "30 seconds: after 30 seconds the wait becomes failure and the actor sees message MSG-12, or message MSG-06 if payment is still unpaid",
          "pros": "One bound for every wait, matching the candidate default",
          "cons": "A slow payment gateway may fail a pay that would have succeeded after 30 seconds"
        },
        {
          "id": "B",
          "text": "60 seconds: after 60 seconds the wait becomes failure and the actor sees message MSG-12, or message MSG-06 if payment is still unpaid",
          "pros": "More room for a slow pay or save",
          "cons": "Every actor waits longer before they can retry"
        },
        {
          "id": "C",
          "text": "30 seconds for save, mark, and read; 60 seconds for payment",
          "pros": "Pay can take longer than a plan save",
          "cons": "Two bounds for spec to carry, and actors see different waits"
        }
      ],
      "recommendation": "A — One duration is enough for this phase, and 30 seconds is the candidate default. A longer pay-only bound can wait until real waits are seen. The bound must stay a duration, not “until it finishes.”",
      "rests_on": "The wait bound was open on candidate 1, default 30 seconds [observed: docs/prd/INIT-HF-001/1.md]; waits show message MSG-11 and become failure after the bound [observed: docs/prd/INIT-HF-001/1.md nfr]; requirement REQ-13 shows message MSG-11 until the wait bound, then message MSG-12 [observed: docs/prd/INIT-HF-001/1.md REQ-13]",
      "answer": "B- payment gateway- 5 mins",
      "answered_by": "owner",
      "carried_from": "readiness Q10"
    },
    {
      "id": "Q26",
      "targets": [
        "C4"
      ],
      "round": 4,
      "question": "What words does each refusal, error, empty state, and wait show?",
      "scenario": "A subscriber, kitchen staff, the delivery person, or admin meets a cancel-after-timeline refusal, a failed pay, an empty list, an unauthorized action, a wait, or a failed save. Candidate 1 leaves wording open, with default words on each message. Exact words are a two-way door; what happened and what to do next still need to be settled. Messages can take different words, so one option may accept the defaults for some and not others.",
      "example": "Message MSG-05 This meal can no longer be cancelled. You can pause or skip a later meal on the plan. Message MSG-06 Payment did not go through. The plan is unpaid. You can try paying again. Message MSG-07 There is no booked meal to mark. Check again when a subscriber books. Message MSG-08 There is no ready meal to deliver. Check again when kitchen marks a meal ready. Message MSG-09 There are no orders yet. Check again after a subscriber books. Message MSG-10 You cannot do that on this order. Use the action for your role. Message MSG-11 Still working. Stay on this step. A save, mark, or read can take up to 60 seconds. A pay can take up to 5 minutes. Message MSG-12 That did not finish. Try again.",
      "options": [
        {
          "id": "A",
          "text": "Use every default: message MSG-05, message MSG-06, message MSG-07, message MSG-08, message MSG-09, message MSG-10, message MSG-11, and message MSG-12 as written on candidate 1",
          "pros": "Each message already says what happened and what to do next",
          "cons": "The defaults may not match the 60-second and 5-minute wait bounds from Q10"
        },
        {
          "id": "B",
          "text": "Use the defaults, and change message MSG-11 to name the wait: still working, stay on this step, a save mark or read can take up to 60 seconds, a pay can take up to 5 minutes",
          "pros": "Wait copy matches the bounds Q10 set",
          "cons": "Wait copy is longer than the default"
        },
        {
          "id": "C",
          "text": "Use the defaults for message MSG-05, message MSG-07, message MSG-08, message MSG-09, message MSG-10, and message MSG-12; rewrite message MSG-06 and message MSG-11",
          "pros": "Pay and wait copy can be rewritten",
          "cons": "Leaves two messages unsettled unless the rewrite is given now"
        }
      ],
      "recommendation": "B — The defaults already say what happened and what to do next. Q10 set two wait bounds, so the wait message should name them. Other messages can keep their defaults.",
      "rests_on": "Message wording was open on candidate 1, default each MSG default [observed: docs/prd/INIT-HF-001/1.md]; message MSG-11 default words are Still working. Stay on this step. [observed: docs/prd/INIT-HF-001/1.md MSG-11]; Q10 set 60 seconds for a save, mark, or read and 5 minutes for payment [observed: Q10]",
      "answer": "B — Use the defaults, and change message MSG-11 to name the wait: still working, stay on this step, a save mark or read can take up to 60 seconds, a pay can take up to 5 minutes",
      "answered_by": "owner",
      "carried_from": "readiness Q11"
    },
    {
      "id": "Q27",
      "targets": [
        "C4"
      ],
      "round": 4,
      "question": "Is assumption ASM-01 confirmed — problem frequency, cost, and source are unknown — or refuted?",
      "scenario": "Outline Q1 recorded evidence none: no frequency, cost, or source. Candidate 1 carries that as open assumption ASM-01, a fact the product-manager can check now. Success still counts booked versus delivered if demand stays unmeasured. This is a checkable fact, so confirmed and refuted come first.",
      "example": "Assumption ASM-01 is confirmed: problem frequency, cost, and source are unknown. Evidence none. Success still counts booked versus delivered.",
      "options": [
        {
          "id": "A",
          "text": "Confirmed: problem frequency, cost, and source are unknown; no count, cost, or source is available for this item",
          "pros": "Matches outline Q1 and the brief, which gives no counts",
          "cons": "Success still rests on unmeasured demand"
        },
        {
          "id": "B",
          "text": "Refuted: problem frequency, cost, and source are known, and the candidate should carry those observed values",
          "pros": "Success can rest on observed demand",
          "cons": "This run has no observed frequency, cost, or source to quote"
        }
      ],
      "recommendation": "A — The brief is one line with no counts, and outline Q1 already recorded evidence none. Confirming keeps that honest. Refuting it now would need observed numbers this run does not have.",
      "rests_on": "Assumption ASM-01 is open, evidence none: problem frequency, cost, and source are unknown [observed: docs/prd/INIT-HF-001/1.md ASM-01]; outline problem evidence is none, frequency unknown, cost unknown, source not given [observed: docs/outline/INIT-HF-001.md ## problem]; the intake ask is one sentence naming a delivery app for subscribed healthy meals [observed: intake ## intake]",
      "answer": "A — Confirmed: problem frequency, cost, and source are unknown; no count, cost, or source is available for this item",
      "answered_by": "owner",
      "carried_from": "readiness Q12"
    },
    {
      "id": "Q28",
      "targets": [
        "C4"
      ],
      "round": 4,
      "question": "Is assumption ASM-02 confirmed — the cancel timeline is currently 24 hours and the business can change it — or refuted?",
      "scenario": "A subscriber can cancel a booked meal before the cancel timeline. Outline Q13 set that timeline as currently 24 hours, and said the business can change it later. Candidate 1 carries that as open assumption ASM-02, evidence assumed. Cancel-after-timeline shows message MSG-05. Confirmed and refuted come first.",
      "example": "Assumption ASM-02 is confirmed: the cancel timeline is currently 24 hours, and the business can change it later. A subscriber who tries to cancel after 24 hours sees message MSG-05.",
      "options": [
        {
          "id": "A",
          "text": "Confirmed: the cancel timeline is currently 24 hours, and the business can change it later",
          "pros": "Matches outline Q13, and requirement REQ-04 and requirement REQ-05 can use 24 hours until the business changes it",
          "cons": "The 24 hours still rests on the PM’s Q13 reply, not on a separate written policy"
        },
        {
          "id": "B",
          "text": "Refuted: the current cancel timeline is not 24 hours; cancel uses whatever timeline the business sets",
          "pros": "Stops the candidate using a wrong hour count",
          "cons": "Requirement REQ-04 and requirement REQ-05 need the replacement timeline in this round"
        },
        {
          "id": "C",
          "text": "Overridden: keep 24 hours as the working timeline without a further check; the business can still change it later",
          "pros": "The candidate can go on with a named bound",
          "cons": "The 24 hours stays unchecked"
        }
      ],
      "recommendation": "A — Outline Q13 already named 24 hours and that the business can change it. Confirming carries that decision. Refuting it needs a different current timeline; overriding it would leave the hour count unchecked.",
      "rests_on": "Assumption ASM-02 is open, evidence assumed: the cancel timeline is currently 24 hours and the business can change it [observed: docs/prd/INIT-HF-001/1.md ASM-02]; outline Q13 reply set subscriber cancel before a set timeline, currently 24 hours, business can change it later [observed: docs/outline/INIT-HF-001.md Q13]; requirement REQ-05 refuses cancel after the cancel timeline and shows message MSG-05 [observed: docs/prd/INIT-HF-001/1.md REQ-05]",
      "answer": "the expectation is that is a configuration set by admin- default - 24 hrs",
      "answered_by": "owner",
      "carried_from": "readiness Q13"
    },
    {
      "id": "Q29",
      "targets": [
        "C12"
      ],
      "round": 4,
      "question": "Should subscriber notices of ready, cancelled, or delivered be cut from this item, left later, or brought in?",
      "scenario": "Kitchen marks a meal ready or cancelled, and the delivery person marks it delivered. Candidate 1 leaves subscriber notices as discovered surface, default later: the subscriber can read meal state on the plan. Spec would otherwise guess whether the subscriber is told when the meal changes. This question does not block spec if the default stands.",
      "example": "Subscriber notices of ready, cancelled, or delivered wait for a later phase. In this phase the subscriber can read meal state on the plan.",
      "options": [
        {
          "id": "A",
          "text": "Cut: this item does not notify the subscriber; the subscriber reads meal state on the plan",
          "pros": "Smallest first phase",
          "cons": "The subscriber is not told when kitchen or delivery changes the meal"
        },
        {
          "id": "B",
          "text": "Later: subscriber notices wait for a later phase; this phase the subscriber can read meal state on the plan",
          "pros": "Matches the candidate default, and the subscriber can still see state",
          "cons": "The subscriber must open the plan to learn ready, cancelled, or delivered"
        },
        {
          "id": "C",
          "text": "Bring in: the subscriber is notified when a meal is ready, cancelled, or delivered",
          "pros": "The subscriber learns the meal change without opening the plan",
          "cons": "Adds a notice surface the outline did not list, inside the 8-week appetite"
        }
      ],
      "recommendation": "B — The job is receiving booked meals, and the subscriber can already read meal state on the plan. Notices are useful, but the job does not fail without them in this phase. Later keeps the 8-week appetite on plan, book, pay, kitchen, delivery, and admin.",
      "rests_on": "Subscriber notices were discovered surface on candidate 1, default later [observed: docs/prd/INIT-HF-001/1.md]; kitchen staff mark a meal ready or cancelled [observed: docs/prd/INIT-HF-001/1.md REQ-08]; the delivery person marks a meal delivered [observed: docs/prd/INIT-HF-001/1.md REQ-09]",
      "answer": "share the meal lifecycle to the subscriber-",
      "answered_by": "owner",
      "carried_from": "readiness Q14"
    },
    {
      "id": "Q30",
      "targets": [
        "C4"
      ],
      "round": 4,
      "question": "Who names the meal on a booked slot for work item INIT-HF-001?",
      "scenario": "A subscriber books a meal for a slot (requirement REQ-03) and kitchen staff open that booked meal (requirement REQ-38). Open question OPQ-01 is still open: who names the meal. Readiness Q3 already brought meal identity in so kitchen staff see the meal and the slot, but it did not settle who names the meal. Spec would otherwise guess whether the subscriber, kitchen staff, or admin names it.",
      "example": "When a subscriber books a meal for a slot, the subscriber names the meal. Kitchen staff see that name and the slot.",
      "options": [
        {
          "id": "A",
          "text": "The subscriber names the meal when booking; kitchen staff see that name and the slot",
          "pros": "Matches open question OPQ-01’s default, and requirement REQ-03 already has the subscriber see the meal and the slot",
          "cons": "The subscriber must supply a meal name the product does not list from a catalog"
        },
        {
          "id": "B",
          "text": "Kitchen staff name the meal for each slot; the subscriber sees that name when they book",
          "pros": "Kitchen staff name what they will prepare",
          "cons": "The subscriber cannot name the meal they book, and kitchen staff must name every slot before booking"
        },
        {
          "id": "C",
          "text": "Admin names the meal for each slot; the subscriber and kitchen staff see that name",
          "pros": "One named list of meals without a nutrition catalog",
          "cons": "Adds an admin naming step the outline did not list, inside the 8-week appetite"
        }
      ],
      "recommendation": "A — Open question OPQ-01’s default already has the subscriber name the meal at booking, and requirement REQ-03 already shows the subscriber the meal and the slot. Kitchen staff naming or admin naming would add a step readiness Q3 did not require.",
      "rests_on": "Open question OPQ-01 default has the subscriber name the meal when booking and kitchen see that name and the slot [observed: docs/prd/INIT-HF-001/1.md OPQ-01]; readiness Q3 brought in that kitchen staff see the meal and the slot [observed: Q3]; requirement REQ-03 has the subscriber book a meal for a slot and see the meal and the slot [observed: docs/prd/INIT-HF-001/1.md REQ-03]",
      "answer": "meals are pre set by admin- he creates the meals in the admin portal- new meals are added and exisitng ones can be removed aswell. In case of removal the meal plan needs transfer confirmation to new meal plan by the admin",
      "answered_by": "owner",
      "carried_from": "readiness Q15"
    },
    {
      "id": "Q31",
      "targets": [
        "C4"
      ],
      "round": 4,
      "question": "How are sign-in email and password made safe on work item INIT-HF-001?",
      "scenario": "A subscriber signs up with email and signs in (requirement REQ-34). Kitchen staff or the delivery person signs in after admin added them (requirement REQ-35). The first person who signs up becomes admin (requirement REQ-36). Open question OPQ-02 is still open: how sign-in email and password are made safe. Spec would otherwise guess what is rejected and whether a password is shown. Email and password can take different handling, so one option may accept the default for one input and not the other. Round 3 now has 4 questions because readiness Q15 added admin meal create and remove as discovered surface still to ask.",
      "example": "Sign-in email is rejected when it is empty or malformed. A password is never shown.",
      "options": [
        {
          "id": "A",
          "text": "Apply the default to both: reject empty or malformed sign-in email, and never show a password",
          "pros": "Matches open question OPQ-02’s default, and a password is not shown back",
          "cons": "A malformed email is refused, so the actor must correct it before sign-in"
        },
        {
          "id": "B",
          "text": "Apply the default to sign-in email only: reject empty or malformed email. A password is stored and may be shown to admin",
          "pros": "Admin can read a password when supporting an account",
          "cons": "A shown password is a user-visible secret, which the default never shows"
        },
        {
          "id": "C",
          "text": "Apply the default to password only: never show a password. Sign-in email is stored as entered, including empty or malformed",
          "pros": "Sign-up is not blocked on email shape",
          "cons": "An empty or malformed email can be stored and used to sign in"
        }
      ],
      "recommendation": "A — Open question OPQ-02’s default already rejects empty or malformed email and never shows a password. Showing a password to admin, or storing a malformed email, would leave sign-in less safe than that default.",
      "rests_on": "Open question OPQ-02 default is reject empty or malformed email and never show a password [observed: docs/prd/INIT-HF-001/1.md OPQ-02]. Requirement REQ-34 has a subscriber sign up with email and sign in [observed: docs/prd/INIT-HF-001/1.md REQ-34]. Untrusted input handling for sign-in email and password waits on open question OPQ-02 [observed: docs/prd/INIT-HF-001/1.md nfr]",
      "answer": "this is engineering decision and well teken in design phase- not a product call-",
      "answered_by": "owner",
      "carried_from": "readiness Q16"
    },
    {
      "id": "Q32",
      "targets": [
        "C4"
      ],
      "round": 4,
      "question": "Where is sign-in email kept, who can see it, how long is it kept, and on what basis for work item INIT-HF-001?",
      "scenario": "A subscriber signs up with email and signs in (requirement REQ-34). Kitchen staff or the delivery person signs in after admin added them (requirement REQ-35). The first person who signs up becomes admin (requirement REQ-36). Open question OPQ-03 is still open: where sign-in email is kept, who sees it, how long, and on what basis. Spec would otherwise guess the hold, the viewers, and the basis.",
      "example": "Sign-in email is kept on the account while the account exists. That actor and admin see it. Basis: sign-in.",
      "options": [
        {
          "id": "A",
          "text": "Keep sign-in email on the account while the account exists. That actor and admin see it. Basis: sign-in",
          "pros": "Matches open question OPQ-03's default, and the actor can sign in for as long as the account exists",
          "cons": "The email stays after a pause, until the account itself ends"
        },
        {
          "id": "B",
          "text": "Keep sign-in email only for the sign-in attempt. That actor sees it. Basis: sign-in",
          "pros": "Least hold of the email",
          "cons": "The actor cannot sign in again from a kept account email"
        },
        {
          "id": "C",
          "text": "Keep sign-in email on the account while the account exists. That actor, admin, kitchen staff, and the delivery person see it. Basis: sign-in",
          "pros": "Kitchen staff and the delivery person can match a meal to a signed-in person",
          "cons": "Kitchen staff and the delivery person were not named as viewers of sign-in email"
        }
      ],
      "recommendation": "A — Open question OPQ-03's default already keeps the email on the account while the account exists, seen by that actor and admin, for sign-in. A shorter hold would drop sign-in between visits, and adding kitchen staff or the delivery person as viewers is not needed for them to act on meals.",
      "rests_on": "Open question OPQ-03 default is kept on the account while the account exists and seen by that actor and admin with basis sign-in [observed: docs/prd/INIT-HF-001/1.md OPQ-03]; requirement REQ-34 has a subscriber sign up with email and sign in [observed: docs/prd/INIT-HF-001/1.md REQ-34]; sign-in email retention waits on open question OPQ-03 [observed: docs/prd/INIT-HF-001/1.md nfr]",
      "answer": "A — Keep sign-in email on the account while the account exists. That actor and admin see it. Basis: sign-in",
      "answered_by": "owner",
      "carried_from": "readiness Q17"
    },
    {
      "id": "Q33",
      "targets": [
        "C12",
        "C4"
      ],
      "round": 4,
      "question": "Should admin meal create and remove, and meal-plan transfer confirmation on removal, be cut from this item, left later, or brought in?",
      "scenario": "Readiness Q15 settled open question OPQ-01: meals are preset by admin, who creates meals in the admin portal, can add new meals and remove existing ones, and on removal admin confirms transfer of the meal plan to a new meal plan. The outline in-scope admin work is scope item SCP-09: admin tracks orders. Readiness Q3 already brought in meal identity so kitchen staff see the meal and the slot. Admin creating and removing meals, and transfer confirmation on removal, are beyond the outline. Spec would otherwise guess whether that admin meal list is in this phase.",
      "example": "Admin meal create and remove, and meal-plan transfer confirmation on removal, are in this item. Admin creates meals in the admin portal, can add new meals and remove existing ones. If a meal is removed, admin confirms transfer of the meal plan to a new meal plan. Kitchen staff see the meal and the slot. A nutrition catalog stays out.",
      "options": [
        {
          "id": "A",
          "text": "Cut: this item does not add admin meal create or remove, and does not add meal-plan transfer confirmation on removal. Kitchen staff still see the meal and the slot as readiness Q3 brought in",
          "pros": "Keeps the 8-week phase on the outline scope, including admin tracking orders",
          "cons": "Readiness Q15 named admin as who presets meals, and a cut leaves no admin meal list in this item"
        },
        {
          "id": "B",
          "text": "Later: admin meal create and remove, and meal-plan transfer confirmation on removal, wait for a later phase. This phase kitchen staff still see the meal and the slot",
          "pros": "Names the surface for later, and keeps this phase on the outline",
          "cons": "This phase still has no admin meal list, while readiness Q15 said admin presets the meals"
        },
        {
          "id": "C",
          "text": "Bring in: admin creates meals in the admin portal, can add new meals and remove existing ones. If a meal is removed, admin confirms transfer of the meal plan to a new meal plan",
          "pros": "Matches readiness Q15, and kitchen staff can see a meal admin created",
          "cons": "Adds admin meal create, remove, and transfer confirmation the outline did not list, inside the 8-week appetite. A nutrition catalog stays out"
        }
      ],
      "recommendation": "C — Readiness Q3 already requires kitchen staff to see the meal this phase, and readiness Q15 named admin as who presets those meals. Cut or later would leave this phase with meal identity and no admin meal list to create the meals kitchen staff must see.",
      "rests_on": "Readiness Q15 answer is meals are preset by admin who creates meals in the admin portal and can add new meals and remove existing ones and on removal admin confirms transfer to a new meal plan [observed: Q15]; readiness Q3 brought in that kitchen staff see the meal and the slot [observed: Q3]; outline in-scope admin work is scope item SCP-09 admin tracks orders [observed: docs/outline/INIT-HF-001.md ## scope]; nutrition catalog and recommendations are out of scope [observed: docs/outline/INIT-HF-001.md ## non-goals]",
      "answer": "C — Bring in: admin creates meals in the admin portal, can add new meals and remove existing ones. If a meal is removed, admin confirms transfer of the meal plan to a new meal plan",
      "answered_by": "owner",
      "carried_from": "readiness Q18"
    },
    {
      "id": "Q34",
      "targets": [
        "C4"
      ],
      "round": 4,
      "question": "How should work item INIT-HF-001 leave the candidate-1 readiness loop now that round 5 is at the cap and candidate 1 is still handover no?",
      "scenario": "Candidate 1 was last revised at commit d2d463b and was not revised after rounds 3 or 4. Round 4 still found material FAIL on row R8 (assumption ASM-03 stays open after readiness Q4 closed it refuted), row R12 and row R18 (readiness Q18 brought in admin meal create and remove, which the candidate does not name), and lint FAIL on row V5 (readiness Q15, Q16, Q17 and Q18 are answered and not folded). The facts would send the loop round again. The contract cap is 5 rounds, so this round asks the owner how to leave the loop. Only the product-manager answers this question, in person.",
      "example": "Round 5 is at the readiness cap. Candidate 1 is handover no: row R8, row R12, row R18 and row V5 still fail. The owner chooses upstream: reshape the outline, because kill assumption ASM-03 was closed refuted and readiness Q5 chose no replacement.",
      "options": [
        {
          "id": "A",
          "text": "Accept: keep this phase as the capabilities whose rows already pass, and move what is not ready to the Later list as a scope-change. Record each failing row as an accepted risk: row R8 because assumption ASM-03 is still open after readiness Q4 closed it refuted, row R12 and row R18 because admin meal create and remove from readiness Q18 is not named on the candidate, and row V5 because readiness Q15, Q16, Q17 and Q18 are not folded. The paper goes on with those risks named",
          "pros": "The loop ends, and the gate sees every accepted risk",
          "cons": "A refuted kill and unfolded answers stay on the paper, and a scope cut does not close assumption ASM-03"
        },
        {
          "id": "B",
          "text": "Extend once: grant one more readiness round so candidate 1 can be revised, fold readiness Q15, Q16, Q17 and Q18, and name the admin meal surface",
          "pros": "One more author round can fold the settled answers and the discovered surface",
          "cons": "Row R8 has failed in rounds 1, 2, 3 and 4, the candidate was not revised after rounds 3 or 4, and one more round still cannot carry a refuted kill without a replacement"
        },
        {
          "id": "C",
          "text": "Upstream: reshape the outline. Readiness Q4 closed kill assumption ASM-03 refuted, readiness Q5 chose no replacement, and row R8 has failed in four rounds",
          "pros": "The outline can set a new kill, shape or delivery line with the refutation in view, which readiness Q5 already chose",
          "cons": "This candidate stops, and later readiness waits on a new outline"
        },
        {
          "id": "D",
          "text": "Stop: this item cannot be done as scoped. The product-manager may split it",
          "pros": "Ends the loop with a named reason",
          "cons": "The job of repeating booked meals stays undone, and a split is extra triage"
        }
      ],
      "recommendation": "C — Row R8 has failed in rounds 1, 2, 3 and 4, readiness Q4 closed kill assumption ASM-03 refuted, and readiness Q5 already chose no replacement and reshape. Accept with a scope cut cannot close that refuted kill, and extend would spend the one extra round on a candidate that was not revised after rounds 3 or 4.",
      "rests_on": "Candidate 1 is handover no with material FAIL on row R8, row R12 and row R18 and lint FAIL on row V5 [observed: docs/readiness/INIT-HF-001/report.md]; candidate 1 was last revised at commit d2d463b and was not revised after rounds 3 or 4 [observed: docs/prd/INIT-HF-001/1.md]; readiness Q4 closed assumption ASM-03 refuted [observed: docs/readiness/INIT-HF-001/questions.md]; readiness Q5 chose no replacement this round and reshape the outline [observed: docs/readiness/INIT-HF-001/questions.md]; lint of candidate 1 still fails answer-unfolded for readiness Q15, Q16, Q17 and Q18 [observed: docs/prd/INIT-HF-001/1.md]; row R8 failed in rounds 1, 2, 3 and 4 [observed: docs/readiness/INIT-HF-001/report.md]; the readiness loop cap is 5 rounds [observed: prayog-skills/delivery-contract.yaml]",
      "answer": "B — Extend once: grant one more readiness round so candidate 1 can be revised, fold readiness Q15, Q16, Q17 and Q18, and name the admin meal surface",
      "answered_by": "owner",
      "carried_from": "readiness Q19"
    },
    {
      "id": "Q35",
      "targets": [
        "C4"
      ],
      "round": 4,
      "question": "Where are admin-created meals kept, who can see them, how long are they kept, and on what basis?",
      "scenario": "Admin creates a meal (requirement REQ-52: admin creates a meal and sees the meal they created). The subscriber books a meal admin created (requirement REQ-03: a subscriber books a meal admin created for a slot). Kitchen staff see that meal and the slot (requirement REQ-38: kitchen staff open a booked meal and see the meal admin created and the slot). Open question OPQ-04 (open question: where admin-created meals are kept, who sees them, how long, and on what basis) is still open. Spec would otherwise guess the hold, the viewers, and the basis.",
      "example": "Admin-created meals are kept while the meal exists. Admin, the subscriber who books, and kitchen staff see them. Basis: meal fulfilment.",
      "options": [
        {
          "id": "A",
          "text": "Keep admin-created meals while the meal exists. Admin, the subscriber who books, and kitchen staff see them. Basis: meal fulfilment",
          "pros": "Matches open question OPQ-04's default, and the actors who already see the meal can keep seeing it",
          "cons": "A removed meal drops from the list, so a later audit of that meal name is gone"
        },
        {
          "id": "B",
          "text": "Keep admin-created meals and never delete them. Admin, the subscriber who books, and kitchen staff see them. Basis: meal fulfilment",
          "pros": "Matches readiness Q8: records are not deleted",
          "cons": "A removed meal stays after admin removed it"
        },
        {
          "id": "C",
          "text": "Keep admin-created meals while the meal exists. Admin only sees them. Basis: meal fulfilment",
          "pros": "Fewest viewers",
          "cons": "The subscriber cannot see the meal they book, and kitchen staff cannot see the meal they prepare"
        }
      ],
      "recommendation": "A — Open question OPQ-04's default already names the hold, the viewers who book and prepare the meal, and meal fulfilment as the basis. Keeping a removed meal forever would fight admin meal remove, which readiness Q18 brought in.",
      "rests_on": "Open question OPQ-04 default is kept while the meal exists, seen by admin, the subscriber who books, and kitchen staff, basis meal fulfilment [observed: docs/prd/INIT-HF-001/1.md OPQ-04]; admin creates meals and can remove them [observed: docs/prd/INIT-HF-001/1.md REQ-52, REQ-53]; readiness Q8 said do not delete meal booking records [observed: docs/readiness/INIT-HF-001/questions.md Q8]",
      "answer": "A — Keep admin-created meals while the meal exists. Admin, the subscriber who books, and kitchen staff see them. Basis: meal fulfilment",
      "answered_by": "owner",
      "carried_from": "readiness Q20"
    },
    {
      "id": "Q36",
      "targets": [
        "C4"
      ],
      "round": 4,
      "question": "How is an admin-created meal name made safe on work item INIT-HF-001?",
      "scenario": "Admin creates a meal (requirement REQ-52: admin creates a meal and sees the meal they created). The subscriber books that meal (requirement REQ-03: a subscriber books a meal admin created for a slot). Kitchen staff see the meal and the slot (requirement REQ-38: kitchen staff open a booked meal and see the meal admin created and the slot). Open question OPQ-05 (open question: how an admin-created meal name is made safe) is still open. Spec would otherwise guess what is rejected when a meal name is stored and shown.",
      "example": "An admin-created meal name is rejected when it is empty or over-long.",
      "options": [
        {
          "id": "A",
          "text": "Reject empty or over-long admin-created meal names",
          "pros": "Matches open question OPQ-05's default, and matches the length check already used for diet profile, kitchen marks, and delivery marks",
          "cons": "Admin must correct an empty or over-long name before the meal is created"
        },
        {
          "id": "B",
          "text": "Store the admin-created meal name as entered, including empty or over-long",
          "pros": "Admin can create a meal without a length check",
          "cons": "An empty or over-long name can be stored and shown to the subscriber and kitchen staff"
        },
        {
          "id": "C",
          "text": "Reject empty admin-created meal names. An over-long name is stored as entered",
          "pros": "A meal always has a name",
          "cons": "An over-long name can still be shown to the subscriber and kitchen staff"
        }
      ],
      "recommendation": "A — Open question OPQ-05's default already rejects empty or over-long meal names. Storing a name as entered would leave the subscriber and kitchen staff with a name the product did not check.",
      "rests_on": "Open question OPQ-05 default is reject empty or over-long meal names [observed: docs/prd/INIT-HF-001/1.md OPQ-05]; admin-created meal name handling waits on open question OPQ-05 [observed: docs/prd/INIT-HF-001/1.md nfr]; diet profile, kitchen mark, and delivery mark reject empty or over-long values [observed: docs/prd/INIT-HF-001/1.md PDC-26]",
      "answer": "name should be less than 32 chars and greater than 5",
      "answered_by": "owner",
      "carried_from": "readiness Q21"
    },
    {
      "id": "Q37",
      "targets": [
        "C6"
      ],
      "round": 4,
      "question": "How should work item INIT-HF-001 leave the candidate-1 readiness loop now that round 6 is the extra round and candidate 1 is still handover no?",
      "scenario": "Candidate 1 was revised at commit 5a474e4 and folded readiness Q15, Q16, Q17, and Q18. Round 6 answered Q20 and Q21. Candidate 1 is still handover no: row R8 fails because assumption ASM-03 (assumption: undelivered booked meals stay at or below 30% in the 8 weeks from first release) stays open after readiness Q4 closed it refuted, row R7a fails because sign-in email and password handling is only an engineering decision, and candidate 1 still leaves open question OPQ-04 (open question: where admin-created meals are kept, who sees them, how long, and on what basis) and open question OPQ-05 (open question: how an admin-created meal name is made safe) open after those answers. The facts would send the loop round again. The extra round is spent, so this round asks the owner how to leave the loop. Only the product-manager answers this question, in person.",
      "example": "Round 6 is the extra readiness round. Candidate 1 is handover no: row R8, row R7a, and unfolded Q20 and Q21 still stand. The owner chooses upstream: reshape the outline, because kill assumption ASM-03 was closed refuted and readiness Q5 chose no replacement.",
      "options": [
        {
          "id": "A",
          "text": "Accept: keep this phase as the capabilities whose rows already pass, and move what is not ready to the Later list as a scope-change. Record each failing row as an accepted risk: row R8 because assumption ASM-03 is still open after readiness Q4 closed it refuted, row R7a because sign-in email and password handling is only an engineering decision, and row V5 because readiness Q20 and Q21 are not folded. The paper goes on with those risks named",
          "pros": "The loop ends, and the gate sees every accepted risk",
          "cons": "A refuted kill and unfolded answers stay on the paper, and a scope cut does not close assumption ASM-03"
        },
        {
          "id": "B",
          "text": "Extend: grant another readiness round so candidate 1 can be revised",
          "pros": "Another author round could fold Q20 and Q21",
          "cons": "The loop was already extended once at readiness Q19, and a second extension is not allowed"
        },
        {
          "id": "C",
          "text": "Upstream: reshape the outline. Readiness Q4 closed kill assumption ASM-03 refuted, readiness Q5 chose no replacement, and row R8 has failed across these rounds",
          "pros": "The outline can set a new kill, shape, or delivery line with the refutation in view, which readiness Q5 already chose",
          "cons": "This candidate stops, and later readiness waits on a new outline"
        },
        {
          "id": "D",
          "text": "Stop: this item cannot be done as scoped. The product-manager may split it",
          "pros": "Ends the loop with a named reason",
          "cons": "The job of repeating booked meals stays undone, and a split is extra triage"
        }
      ],
      "recommendation": "C — Row R8 has failed in rounds 1 through 6, readiness Q4 closed kill assumption ASM-03 refuted, and readiness Q5 already chose no replacement and reshape. Accept cannot close that refuted kill, and extend was already used at readiness Q19.",
      "rests_on": "Candidate 1 is handover no with material FAIL on row R8 and row R7a [observed: docs/prd/INIT-HF-001/1.md]; readiness Q4 closed assumption ASM-03 refuted [observed: docs/readiness/INIT-HF-001/questions.md]; readiness Q5 chose no replacement this round and reshape the outline [observed: docs/readiness/INIT-HF-001/questions.md]; readiness Q19 already granted one extra round [observed: docs/readiness/INIT-HF-001/questions.md]; candidate 1 still leaves OPQ-04 and OPQ-05 open after readiness Q20 and Q21 [observed: docs/prd/INIT-HF-001/1.md]",
      "answer": "C — Upstream: reshape the outline. Readiness Q4 closed kill assumption ASM-03 refuted, readiness Q5 chose no replacement, and row R8 has failed across these rounds",
      "answered_by": "owner",
      "carried_from": "readiness Q22"
    },
    {
      "id": "Q38",
      "targets": [
        "C6"
      ],
      "round": 4,
      "question": "After readiness Q4 refuted the 30% undelivered kill and Q5 chose no replacement, which kill line should INIT-HF-001 use?",
      "scenario": "The outline kill was undelivered booked meals above 30% in 8 weeks. Readiness Q4 closed that assumption refuted. Q5 chose reshape. Delivery stays a first-release must.",
      "example": "Keep the chosen shape. Fail if 90% or fewer booked meals are delivered in 8 weeks from first release.",
      "options": [
        {
          "id": "A",
          "text": "Keep the chosen shape and delivery. Fail if 90% or fewer booked meals are delivered in the 8 weeks from first release. Wrong behaviour: booked meals stay booked or ready past their slot and are not delivered.",
          "pros": "Kill matches the success count inverted, and delivery stays in the job",
          "cons": "The 8 weeks of use have not happened; evidence stays none"
        },
        {
          "id": "B",
          "text": "Cut delivery from this phase and keep booking and payment only",
          "pros": "Removes the delivery path the old kill named",
          "cons": "SCP-03 is a first-release must, and the objective is that a subscriber receives meals"
        },
        {
          "id": "C",
          "text": "Switch to partner kitchens and riders without a subscriber place",
          "pros": "A shape the outline already listed",
          "cons": "Subscriber actions split, and partner riders can still leave meals undelivered"
        }
      ],
      "recommendation": "A — Q5 already refused cutting delivery and refused partner fulfilment; the replacement kill should use the same count as success",
      "rests_on": "readiness Q4 closed ASM-03 refuted [observed: docs/readiness/INIT-HF-001/questions.md]; readiness Q5 chose reshape [observed: docs/readiness/INIT-HF-001/questions.md]; success is more than 90% of booked meals delivered in 8 weeks [observed: docs/outline/INIT-HF-001.md ## success-measure]",
      "answer": "A — Keep the subscriber-kitchen-delivery-admin shape and delivery in this phase. Replace the refuted kill: the shape fails if 90% or fewer booked meals are delivered in the 8 weeks from first release. Wrong behaviour: booked meals stay booked or ready past their slot and are not delivered. Evidence: none.",
      "answered_by": "acting"
    },
    {
      "id": "Q39",
      "targets": [
        "C1",
        "C3"
      ],
      "round": 5,
      "question": "Which candidate for work item INIT-HF-001 do you promote?",
      "scenario": "Readiness handed candidate 1 over, and candidate 2 is the red team's no-rival record, so there is one candidate. The evaluation recommends candidate 1. Only the product-manager's answer promotes.",
      "example": "Promote candidate 1. It is the only candidate readiness handed over, and it meets the outline objective.",
      "options": [
        {
          "id": "A",
          "text": "Promote candidate 1: the subscriber-kitchen-delivery-admin shape that meets the outline objective",
          "pros": "Candidate 1 is handover yes, meets the must-hold lines and first-release must items, and is the only candidate",
          "cons": "Assumption ASM-03 stays a release bet with evidence none"
        },
        {
          "id": "B",
          "text": "Do not promote candidate 1; send it back for revision",
          "pros": "Another author pass can change the candidate before a live PRD exists",
          "cons": "Readiness already handed candidate 1 over, and there is no rival shape to promote instead"
        }
      ],
      "recommendation": "A — Candidate 1 is the only candidate, readiness handed it over, and it meets the outline objective. Candidate 2 is a no-rival record, so there is no other candidate to promote.",
      "rests_on": "Candidate 1 is handover yes [observed: docs/readiness/INIT-HF-001/report.md]; candidate 2 is a no-rival record [observed: docs/prd/INIT-HF-001/2.md]; candidate 1 carries the outline objective, including objective line OBJ-01, objective line OBJ-02, and objective line OBJ-03 [observed: docs/prd/INIT-HF-001/1.md]; the evaluation recommends candidate 1 [observed: docs/readiness/INIT-HF-001/evaluation.md]",
      "answer": "A — Promote candidate 1: the subscriber-kitchen-delivery-admin shape that meets the outline objective",
      "answered_by": "owner",
      "carried_from": "readiness Q23"
    },
    {
      "id": "Q40",
      "targets": [
        "C12"
      ],
      "round": 5,
      "question": "Should INIT-HF-001 keep this 8-week phase as scoped, or move pause, skip, and custom diet profiles to a later phase, now that six owner choices wait in the decision packet?",
      "scenario": "Promoted readiness round 1 sent the item back because packet Q1 is a root scope-change. The provisional answer moved pause, skip, and custom diet profiles to a later phase. The owner already answered A: keep this phase as scoped, including scope item SCP-05 and scope item SCP-06. The current kill stays: fail if 90% or fewer booked meals are delivered in 8 weeks.",
      "example": "Keep this phase as scoped: scope item SCP-01 through scope item SCP-13 stay in, including pause, skip, and custom diet profiles.",
      "options": [
        {
          "id": "A",
          "text": "Keep this phase as scoped: scope item SCP-01 through scope item SCP-13 stay in, including pause, skip, and custom diet profiles",
          "pros": "The candidate already covers the outline scope and the bring-ins",
          "cons": "The owner still has six choices to resolve in one packet"
        },
        {
          "id": "B",
          "text": "Move pause, skip, and custom diet profiles (scope item SCP-05 and scope item SCP-06) to a later phase; keep the first-release musts and the bring-ins this job already uses",
          "pros": "The packet sits on a smaller phase, matching the cap signal",
          "cons": "Pause, skip, and diet were brought into this item on the outline"
        },
        {
          "id": "C",
          "text": "Cut delivery of a booked meal (scope item SCP-03) from this phase and keep booking and payment only",
          "pros": "Removes the delivery path the kill counts",
          "cons": "Scope item SCP-03 is a first-release must, and the objective is that a subscriber receives meals"
        }
      ],
      "recommendation": "B — The packet holds more owner choices than the cap, so a smaller phase is the packet's own signal. Pause, skip, and diet are the outline's may-flex items; cutting delivery would break a first-release must.",
      "rests_on": "Decision packet cap is 5 owner choices [observed: prayog-skills/delivery-contract.yaml]; outline may-flex items are scope item SCP-05 and scope item SCP-06 [observed: docs/outline/INIT-HF-001.md]; first-release must includes scope item SCP-03 deliver a booked meal [observed: docs/outline/INIT-HF-001.md]; owner answered packet Q1 A, keep this phase as scoped [observed: docs/readiness/INIT-HF-001/decisions.md]",
      "answer": "A — Keep this phase as scoped: scope item SCP-01 through scope item SCP-13 stay in, including pause, skip, and custom diet profiles",
      "answered_by": "owner",
      "carried_from": "decisions Q1"
    }
  ],
  "handoff": {
    "stage": "write-outline",
    "outcome": "pass"
  }
}
```
