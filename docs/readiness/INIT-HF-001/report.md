---
contract-version: 3
skill: run-readiness
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: nirman-box/healthy-foods-meta
role: product-manager
lane: pm
act: judge
actor: cursor-agent
actor-type: agent
on-behalf-of: Ankit Verma
contributors: none
model: grok-4.7
---

# Readiness — INIT-HF-001

Stage `candidate-1`, round 2. Candidate 1 was revised after round 1 and lint of the candidate is PASS. Round 1 history is kept. Q4 closed kill assumption ASM-03 refuted. Q5 chose no replacement. The revised candidate leaves ASM-03 open and records that the owner withdrew those closes; the question log still holds Q4 refute and Q5 no replacement. Candidate 1 is handover no. Next step: revise candidate 1.

## impact

A subscriber starts a repeating plan, books, pays, pauses or skips, sets a diet profile, sets a drop-off, and cancels before the cancel timeline. Kitchen staff mark a booked meal ready or cancelled. A delivery person delivers a ready meal. Admin tracks every order. Payment goes through Razorpay. Round 1 brought in sign-in, drop-off, meal identity, and sharing the meal lifecycle with the subscriber. The revise folded those answers into candidate 1. The kill line Q4 refuted is still open on the candidate.

## grounding

Catalogue seams only, never as-built:

- healthy-foods — subscriber, kitchen, delivery, and admin actions on the plan and the booked meal
- healthy-foods-api — meal booking record and counts
- Razorpay — outside party for payment at the gateway

## questions

Round 1 asked Q1–Q14. No new question this round: Q4 already closed ASM-03, and Q5 already chose no replacement. Settled answers are not asked again.

Q1 sign-in brought in: subscriber email signup now, social login and mobile later; kitchen and delivery login after admin adds them; first logged-in user is admin.
Q2 drop-off brought in: subscriber sets address and location pin, maps navigation, delivery person sees the same.
Q3 meal identity brought in: kitchen sees the meal and the slot.
Q4 ASM-03 closed refuted.
Q5 no replacement this round.
Q6 payment details stay in the application; gateway provider manages payment; admin tracks payments and subscriptions tagged to users. Razorpay is the gateway.
Q7 diet profile kept while the plan exists, seen by subscriber and kitchen, basis meal preparation.
Q8 meal booking records are not deleted; dashboard slices metrics for admin.
Q9 input handling as answered.
Q10 wait 60 seconds; payment gateway 5 minutes.
Q11 message defaults, MSG-11 names the wait bounds.
Q12 ASM-01 confirmed.
Q13 cancel timeline is admin configuration, default 24 hours.
Q14 share the meal lifecycle to the subscriber.

## eval

Blind score of revised candidate 1. Lint of the candidate: PASS. Round 2 re-judges ids the revise touched and what Q1–Q14 decide. Rows whose text nobody touched keep last round's verdict.

### Pass 1 — delivery bar

| ID | Verdict | Quote |
|---|---|---|
| R1 | PASS | Job: a person who wants healthy meals on a repeating plan gets those meals without arranging each one (PDC-01: job is repeating healthy meals; evidence none; workaround cook, buy, or order one at a time). |
| R2 | PASS | CAP-01 Start and keep a repeating plan, including pause, skip, diet profile, and subscriber sign-in; every REQ cites a CAP. |
| R3 | PASS | REQ-01 The subscriber sees the plan they started / A run: start a plan and read it back. |
| R4 | PASS | REQ-13 The subscriber sees MSG-11 until 60 seconds, then MSG-12. REQ-21 until 5 minutes, then MSG-06 if unpaid. |
| R5 | PASS | REQ-17 The change is refused and they see MSG-10. REQ-34 A subscriber signs up with email and signs in. |
| R6 | PASS | CTR-01 Provider Razorpay, Consumer healthy-foods. CTR-02 Provider healthy-foods-api, Consumer healthy-foods. |
| R7 | PASS | Security specified; Migration N/A — no live product data to move; Rollback N/A — first release of this item. |
| R7a | FAIL | REQ-34 A subscriber signs up with email and signs in. Email is not in untrusted_input. Diet, payment, drop-off, and marks have handling. |
| R7b | FAIL | REQ-34 sign-up with email; REQ-41 Admin sees payments and subscriptions tagged to users. Email and subscriptions are not declared data flows. |
| R8 | FAIL | Open assumption: ASM-03: undelivered booked meals stay at or below 30% in the 8 weeks from first release — kill, evidence none. Q4 closed ASM-03 refuted. |
| R9 | FAIL | None. Readiness round 1 closed every open question. REQ-34 sign-in and REQ-38 kitchen sees the meal and the slot leave spec to guess failed sign-in and who names the meal. |
| R10 | PASS | Nutrition catalog and recommendations, because the job is receiving booked meals, not browsing foods. |
| R11 | FAIL | REQ-37 The delivery person sees that same address and pin, and can use maps navigation. |
| R12 | PASS | Discovered: Actor sign-in — bring-in (PDC-18). Drop-off address and location pin — bring-in (PDC-19). Meal identity for a booked slot — bring-in (PDC-20). Share the meal lifecycle to the subscriber — bring-in (PDC-31). |
| R13 | PASS | Subscriber → healthy-foods; Meal booking record → healthy-foods-api. |
| R14 | PASS | JRN-04 1. Admin adds the delivery person; the delivery person signs in. 2. Delivery person opens ready meals and sees the ready meal, drop-off address and pin. 3. Delivery person hands the meal over and marks delivered. |
| R15 | PASS | Counted thing: meals booked versus meals delivered. Threshold: more than 90% delivered. Window: 8 weeks from first release. Guardrail: cancelled booked meals stay under 10%. |
| R16 | FAIL | REQ-34 A subscriber signs up with email and signs in — no MSG for a failed sign-in. JRN-01 step 4 Subscriber sets a drop-off address and pin — what the subscriber sees is not said. |
| R17 | PASS | STA-01 booked; STA-02 ready; STA-03 cancelled; STA-04 delivered. Lifecycle create in, change in, retire in, dependency-lost in. |
| R18 | PASS | Discovered actor sign-in bring-in PDC-18; drop-off bring-in PDC-19; meal identity bring-in PDC-20; subscriber lifecycle bring-in PDC-31; social login and mobile later PDC-18. |

Material FAIL count: 6 (R7a, R7b, R8, R9, R11, R16).

### Pass 2 — consistency

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | FAIL | should-fix | REQ-37 can use maps navigation. REQ-42 Admin opens the dashboard. |
| V2 | PASS | none | Adjacent live PRDs: none. `docs/prd/` holds no live PRD. |
| V3 | FAIL | critical | REQ-02 The subscriber sees the pause, skip, or diet profile on the plan. |
| V4 | PASS | none | waiting bound 60 s and 5 min match nfr Performance: become failure after 60 seconds, or after 5 minutes for payment. |
| V5 | FAIL | should-fix | PDC-21 Owner withdrew the earlier close. Q4 answer is refute. ASM-03 remains open. |

Critical count: 2 (V3, H1).

### Pass 3 — honesty

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | FAIL | critical | CAP-01 partial cites REQ-02; REQ-02 is the successful pause, skip, or diet save. Admin payments tagged to users (REQ-41) are not in exposures. PDC-21 says the owner withdrew Q4; questions.md Q4 is refute. |

Handover: **no**.

### Recommendation

**revise** candidate 1

1. Candidate 1 is handover no: material FAILs on R7a, R7b, R8, R9, R11, R16 and Critical V3, H1. (rows: R7a, R7b, R8, R9, R11, R16, V3, H1)
2. ASM-03 is still open on the candidate after Q4 closed it refuted; the revise left that close unfolded. (candidate 1, rows: R8, V5)
3. Sign-in email is stored and shown with no untrusted-input handling and no declared data flow; failed sign-in has no MSG. (candidate 1, rows: R7a, R7b, R16)

## manifest

```json
{
  "id": "INIT-HF-001",
  "stage": "candidate-1",
  "round": 2,
  "history": [
    {
      "round": 1,
      "action": "revise",
      "failed": ["R4", "R6", "R7a", "R7b", "R8", "R11", "R14", "R16", "R18", "V1", "V3", "V4", "V5", "H1"],
      "candidate": 1,
      "consistency": false
    }
  ],
  "escalation": null,
  "consistency": false,
  "context_gaps": {"1": 0, "2": 0},
  "regressions": [
    {"row": "R9", "changed": ["REQ-34", "REQ-35", "REQ-36", "REQ-38", "Q1", "Q3"]}
  ],
  "judge": {
    "mode": "sub-agent",
    "brief": "Run /run-readiness INIT-HF-001 in the repo at /Users/ankitverma/Development/experiments/test-apps/healthy-foods-meta. Read only the files your read scope allows; you have no other context."
  },
  "read": [
    "brief",
    "docs/outline/INIT-HF-001.md",
    "docs/prd/INIT-HF-001/1.md",
    "docs/readiness/INIT-HF-001/questions.md",
    "docs/readiness/INIT-HF-001/report.md",
    ".prayog/programme.json",
    ".prayog/service-catalog-nirman-box.yaml",
    "prayog-skills/skills/run-readiness/SKILL.md",
    "prayog-skills/skills/run-readiness/references/checks.md",
    "prayog-skills/skills/write-prd/references/prd-schema.md",
    "prayog-skills/delivery-contract.yaml",
    "prayog-skills/delivery-contract.lock.json",
    "prayog-skills/references/assumptions.md",
    "prayog-skills/references/decision-packet.md",
    "prayog-skills/references/escalation.md",
    "prayog-skills/references/ids.md",
    "prayog-skills/references/judge-context.md",
    "prayog-skills/references/manifest-core.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/references/objective.md",
    "prayog-skills/references/prompt-architecture.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/sources.md"
  ],
  "sources": [
    {"artifact": "prd-candidate", "repo": "nirman-box/healthy-foods-meta", "path": "docs/prd/INIT-HF-001/1.md", "commit": "6009b53efe5edc1212ff70084ae77fed4ef7ab54", "status": "unsigned"},
    {"artifact": "outline", "repo": "nirman-box/healthy-foods-meta", "path": "docs/outline/INIT-HF-001.md", "commit": "5cfdd3535a08f59b75b08b928f429a787f3c6df8", "status": "unsigned"},
    {"artifact": "prd", "repo": "nirman-box/healthy-foods-meta", "path": "docs/prd/INIT-HF-001.md", "commit": "6009b53efe5edc1212ff70084ae77fed4ef7ab54", "status": "missing"}
  ],
  "callouts": [
    {"source": "prd-candidate", "what": "candidate 1 is on initiative/INIT-HF-001 and is not signed on develop", "effect": "readiness judged the lane copy"},
    {"source": "outline", "what": "the outline is on initiative/INIT-HF-001 and is not signed on develop", "effect": "the candidate still cites that outline"},
    {"source": "prd", "what": "no promoted PRD exists at candidate-1", "effect": "the live PRD was not judged"}
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "no",
      "rows": {
        "R1": {"verdict": "PASS", "quote": "Job: a person who wants healthy meals on a repeating plan gets those meals without arranging each one (PDC-01: job is repeating healthy meals; evidence none; workaround cook, buy, or order one at a time)."},
        "R2": {"verdict": "PASS", "quote": "CAP-01 Start and keep a repeating plan, including pause, skip, diet profile, and subscriber sign-in; every REQ cites a CAP."},
        "R3": {"verdict": "PASS", "quote": "REQ-01 The subscriber sees the plan they started / A run: start a plan and read it back."},
        "R4": {"verdict": "PASS", "quote": "REQ-13 The subscriber sees MSG-11 until 60 seconds, then MSG-12. REQ-21 until 5 minutes, then MSG-06 if unpaid."},
        "R5": {"verdict": "PASS", "quote": "REQ-17 The change is refused and they see MSG-10. REQ-34 A subscriber signs up with email and signs in."},
        "R6": {"verdict": "PASS", "quote": "CTR-01 Provider Razorpay, Consumer healthy-foods. CTR-02 Provider healthy-foods-api, Consumer healthy-foods."},
        "R7": {"verdict": "PASS", "material": true, "quote": "Security specified; Migration N/A — no live product data to move; Rollback N/A — first release of this item."},
        "R7a": {"verdict": "FAIL", "quote": "REQ-34 A subscriber signs up with email and signs in. Email is not in untrusted_input."},
        "R7b": {"verdict": "FAIL", "quote": "REQ-34 sign-up with email; REQ-41 Admin sees payments and subscriptions tagged to users. Email and subscriptions are not declared data flows."},
        "R8": {"verdict": "FAIL", "quote": "Open assumption: ASM-03: undelivered booked meals stay at or below 30% in the 8 weeks from first release — kill, evidence none. Q4 closed ASM-03 refuted."},
        "R9": {"verdict": "FAIL", "quote": "None. Readiness round 1 closed every open question. REQ-34 sign-in and REQ-38 kitchen sees the meal and the slot leave spec to guess failed sign-in and who names the meal."},
        "R10": {"verdict": "PASS", "quote": "Nutrition catalog and recommendations, because the job is receiving booked meals, not browsing foods."},
        "R11": {"verdict": "FAIL", "quote": "REQ-37 The delivery person sees that same address and pin, and can use maps navigation."},
        "R12": {"verdict": "PASS", "quote": "Discovered: Actor sign-in — bring-in (PDC-18). Drop-off — bring-in (PDC-19). Meal identity — bring-in (PDC-20). Share the meal lifecycle — bring-in (PDC-31)."},
        "R13": {"verdict": "PASS", "quote": "Subscriber → healthy-foods; Meal booking record → healthy-foods-api."},
        "R14": {"verdict": "PASS", "quote": "JRN-04 1. Admin adds the delivery person; the delivery person signs in. 2. Delivery person opens ready meals and sees the ready meal, drop-off address and pin. 3. Delivery person hands the meal over and marks delivered."},
        "R15": {"verdict": "PASS", "quote": "Counted thing: meals booked versus meals delivered. Threshold: more than 90% delivered. Window: 8 weeks from first release."},
        "R16": {"verdict": "FAIL", "quote": "REQ-34 A subscriber signs up with email and signs in — no MSG for a failed sign-in. JRN-01 step 4 Subscriber sets a drop-off address and pin."},
        "R17": {"verdict": "PASS", "quote": "STA-01 booked; STA-02 ready; STA-03 cancelled; STA-04 delivered. Lifecycle create in, change in, retire in, dependency-lost in."},
        "R18": {"verdict": "PASS", "quote": "Discovered actor sign-in bring-in PDC-18; drop-off bring-in PDC-19; meal identity bring-in PDC-20; subscriber lifecycle bring-in PDC-31."},
        "V1": {"verdict": "FAIL", "severity": "should-fix", "quote": "REQ-37 can use maps navigation. REQ-42 Admin opens the dashboard."},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "Adjacent live PRDs: none."},
        "V3": {"verdict": "FAIL", "severity": "critical", "quote": "REQ-02 The subscriber sees the pause, skip, or diet profile on the plan."},
        "V4": {"verdict": "PASS", "severity": "none", "quote": "waiting bound 60 s and 5 min match nfr Performance: become failure after 60 seconds, or after 5 minutes for payment."},
        "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "PDC-21 Owner withdrew the earlier close. Q4 answer is refute. ASM-03 remains open."},
        "H1": {"verdict": "FAIL", "severity": "critical", "quote": "CAP-01 partial cites REQ-02; REQ-02 is the successful pause, skip, or diet save. Admin payments tagged to users (REQ-41) are not in exposures."}
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {"what": "booked meal and cancel or ready mark", "holds": true, "prose_id": "REQ-38", "quote": "Kitchen staff open a booked meal and see the meal and the slot. REQ-08 mark ready. REQ-33 mark cancelled."},
        {"what": "ready meal and drop-off", "holds": true, "prose_id": "REQ-37", "quote": "The delivery person sees that same address and pin, and can use maps navigation."},
        {"what": "every order's status", "holds": true, "prose_id": "REQ-11", "quote": "Admin sees every order's status."},
        {"what": "diet profile", "holds": true, "prose_id": "PDC-33", "quote": "Kitchen sees the diet profile for meal preparation."}
      ],
      "data_checks": [
        {"data": "payment details", "to": "the application", "holds": true, "prose_id": "PDC-23", "quote": "Payment details stay in the application; Razorpay manages payment at the gateway; admin can track payments and subscriptions tagged to users."},
        {"data": "diet profile", "to": "the repeating plan", "holds": true, "prose_id": "PDC-24", "quote": "Diet profile kept on the repeating plan while the plan exists; seen by subscriber and kitchen staff; basis: meal preparation."},
        {"data": "booked ready cancelled delivered counts", "to": "meal booking record", "holds": true, "prose_id": "PDC-25", "quote": "Booked, ready, cancelled, delivered counts kept on the meal booking record; records are not deleted."},
        {"data": "drop-off address and location pin", "to": "the booked meal", "holds": true, "prose_id": "PDC-32", "quote": "Drop-off address and location pin kept for the booked meal; seen by the subscriber and the delivery person; basis: delivery."}
      ],
      "input_checks": [
        {"input": "diet profile", "holds": true, "prose_id": "PDC-26", "quote": "diet profile reject empty or over-long values."},
        {"input": "payment details", "holds": true, "prose_id": "PDC-26", "quote": "payment details stay in the application and are never shown raw."},
        {"input": "drop-off", "holds": true, "prose_id": "PDC-26", "quote": "drop-off address and pin must be present before the delivery person sees them."},
        {"input": "kitchen ready or cancelled mark", "holds": true, "prose_id": "PDC-26", "quote": "kitchen mark reject empty or over-long values."},
        {"input": "delivery delivered mark", "holds": true, "prose_id": "PDC-26", "quote": "delivery mark reject empty or over-long values."}
      ],
      "state_checks": [
        {"id": "STA-01", "holds": true, "prose_id": "STA-01", "quote": "booked: the subscriber has a meal on the plan for a slot. REQ-03 The meal is booked (STA-01)."},
        {"id": "STA-02", "holds": true, "prose_id": "STA-02", "quote": "ready: kitchen has marked the meal ready. REQ-08 The meal is ready (STA-02)."},
        {"id": "STA-03", "holds": true, "prose_id": "STA-03", "quote": "cancelled: the meal will not be delivered. REQ-04 The meal is cancelled (STA-03)."},
        {"id": "STA-04", "holds": true, "prose_id": "STA-04", "quote": "delivered: the delivery person has handed the meal over. REQ-09 The meal is delivered (STA-04)."}
      ],
      "pending_decisions": []
    }
  ],
  "recommend": {
    "action": "revise",
    "n": 1,
    "reasons": [
      {"id": "1", "text": "Candidate 1 is handover no: material FAILs on R7a, R7b, R8, R9, R11, R16 and Critical V3, H1.", "candidate": 1, "rows": ["R7a", "R7b", "R8", "R9", "R11", "R16", "V3", "H1"]},
      {"id": "2", "text": "ASM-03 is still open on the candidate after Q4 closed it refuted; the revise left that close unfolded.", "candidate": 1, "rows": ["R8", "V5"]},
      {"id": "3", "text": "Sign-in email is stored and shown with no untrusted-input handling and no declared data flow; failed sign-in has no MSG.", "candidate": 1, "rows": ["R7a", "R7b", "R16"]}
    ]
  },
  "handoff": {"stage": "run-readiness", "outcome": "findings"}
}
```
