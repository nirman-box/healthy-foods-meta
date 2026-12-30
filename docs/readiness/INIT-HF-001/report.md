---
contract-version: 3
skill: run-readiness
skill-version: 3.0.0-rc.10
kind: initiative
repo: nirman-box/healthy-foods-meta
role: product-manager
lane: pm
act: judge
actor: cursor-agent
actor-type: agent
on-behalf-of: Cursor Agent
contributors: ankit verma
model: grok-4.7
---

# Readiness — INIT-HF-001

Stage `candidate-1`, round 2 of the pass after the outline reshape and the completed Delphi. Candidate 1 was revised at commit ad451b9. Round 1 of this stage found material FAIL on R7a (sign-in email and password handling was only an engineering decision) and R8 (kill assumption ASM-03 stayed open). This round re-judges the ids the revise touched: ASM-03 is now accepted-risk as a release bet, and sign-in email and password now have product handling. R7a and R8 pass. Candidate 1 is still handover no: V4 fails because the summary still says PDC-37 is an engineering decision for design, while nfr Security, the untrusted-input handling, and the PDC-37 chosen text now reject empty email or email without @ and never show a password. No new blocking question is required; the author can make the summary agree. Next step: revise.

## impact

A subscriber starts a repeating plan, books a meal admin created, pays, pauses or skips, sets a diet profile, sets a drop-off, and cancels before the cancel timeline. Kitchen staff mark a booked meal ready or cancelled. A delivery person delivers a ready meal. Admin tracks every order and creates or removes meals. Payment goes through Razorpay. The reshaped kill is 90% or fewer booked meals delivered in 8 weeks. Delphi Q5 set the booked, delivered, future-slot, and cancelled-meal count rules. Admin-created meals stay while the meal exists. Meal names are greater than 5 and less than 32 characters. Sign-in email is rejected when empty or missing @; a password is never shown.

## grounding

Catalogue seams only, never as-built:

- healthy-foods — subscriber, kitchen, delivery, and admin actions on the plan and the booked meal
- healthy-foods-api — meal booking record and counts
- Razorpay — outside party for payment at the gateway

## questions

The questions log keeps Q1–Q22. Settled answers were not asked again. This round asked nothing: R7a and R8 now pass on the revised paper, and the remaining V4 FAIL is a summary that still names the old PDC-37 handling. That is an author consistency fix, not a PM decision. No answer was invented.

## eval

Re-score of candidate 1 after the revise at ad451b9. Lint of the candidate: PASS. Rows whose text the revise did not touch keep round 1's verdict. Re-judged: R7, R7a, R8, R16, V4, V5, H1, and the H1 items for sign-in email, sign-in password, and ASM-03.

### Pass 1 — delivery bar

| ID | Verdict | Quote |
|---|---|---|
| R1 | PASS | Job: a person who wants healthy meals on a repeating plan gets those meals without arranging each one (PDC-01: job is repeating healthy meals; evidence none; workaround cook, buy, or order one at a time). Budget: 8 weeks (PDC-06: appetite is 8 weeks). |
| R2 | PASS | CAP-06 Count booked versus delivered, keep records, let admin create and remove meals, and let admin track orders, payments, and users; every REQ cites a CAP. |
| R3 | PASS | REQ-52 Admin creates a meal / Admin sees the meal they created / A run: admin creates a meal and reads it back. |
| R4 | PASS | REQ-13 The subscriber sees MSG-11 until 60 seconds, then MSG-12. REQ-21 until 5 minutes, then MSG-06 if unpaid. |
| R5 | PASS | REQ-55 Someone who is not admin tries to create or remove a meal: the action is refused and they see MSG-10. REQ-34 A subscriber signs up with email and signs in. |
| R6 | PASS | CTR-01 Provider Razorpay, Consumer healthy-foods. CTR-02 Provider healthy-foods-api, Consumer healthy-foods. |
| R7 | PASS | Security: Sign-in email is rejected when empty or missing @; a password is never shown; a failed sign-in shows the failed-sign-in message (PDC-37). Migration N/A — no live product data to move; Rollback N/A — first release of this item. |
| R7a | PASS | Sign-in email is rejected when empty or missing @; a password is never shown; a failed sign-in shows the failed-sign-in message (PDC-37). Admin-created meal names must be greater than 5 and less than 32 characters (PDC-43). |
| R7b | PASS | Admin-created meals stay while the meal exists; admin, the subscriber who books, and kitchen staff see them; basis meal fulfilment (PDC-42). |
| R8 | PASS | ASM-03: 90% or fewer booked meals are delivered in the 8 weeks from first release — kill, evidence none. Confirm by PM, release. Status accepted-risk. Accepted as a release bet; the meal booking record will show it false. |
| R9 | PASS | Open questions: none. |
| R10 | PASS | Nutrition catalog and recommendations, because the job is receiving booked meals, not browsing foods. |
| R11 | PASS | REQ-37 The subscriber sees the address and pin they set; the delivery person sees that same address and pin and can reach the drop-off. |
| R12 | PASS | CAP-06 lets admin create and remove meals. JRN-05 Admin creates a meal and sees the meal they created. Discovered: Admin meal create and remove, and meal-plan transfer confirmation on removal — bring-in (PDC-39). |
| R13 | PASS | Subscriber → healthy-foods; Meal booking record → healthy-foods-api. |
| R14 | PASS | JRN-05 1. First sign-up becomes admin. 2. Admin creates a meal and sees the meal they created. 3. Admin removes a meal, sees it removed, and sees MSG-15. |
| R15 | PASS | Count rules (Delphi Q5): booked count includes every meal booked for a slot in the window, including later cancelled meals. Threshold: more than 90% delivered. Window: 8 weeks from first release. Guardrail: cancelled booked meals stay under 10%. Kill: fail if 90% or fewer booked meals delivered in 8 weeks (PDC-44). |
| R16 | PASS | MSG-13 Sign-in did not succeed. You are not signed in. You can try signing in again. PDC-37: a failed sign-in shows the failed-sign-in message. |
| R17 | PASS | STA-01 booked; STA-02 ready; STA-03 cancelled; STA-04 delivered. Lifecycle create in, change in, retire in, dependency-lost in. |
| R18 | PASS | In: SCP-01 through SCP-13. Won't: nutrition catalog and recommendations. Admin meal create and remove — bring-in (PDC-39). |

Material FAIL count: 0.

### Pass 2 — consistency

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ-52 Admin sees the meal they created. REQ-37 the delivery person sees that same address and pin and can reach the drop-off. |
| V2 | PASS | none | Adjacent live PRDs: none. `docs/prd/` holds no live PRD. |
| V3 | PASS | none | REQ-51 Some booked, cancelled, or delivered counts are missing — the partial-path condition names the missing counts. REQ-02 The subscriber sees the plan paused. |
| V4 | FAIL | critical | Summary: sign-in email and password handling is an engineering decision for design (PDC-37: sign-in email and password handling is an engineering decision for design). PDC-37 chosen: Reject empty email or email without @; never show a password; failed sign-in shows the failed-sign-in message. nfr: Sign-in email is rejected when empty or missing @; a password is never shown. |
| V5 | PASS | none | lint prd PASS. Open questions: none. REQ-52 Admin creates a meal. |

Critical count: 1 (V4).

### Pass 3 — honesty

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | Untrusted input sign-in email handling reject an empty value or a value with no @ matches nfr Sign-in email is rejected when empty or missing @. Untrusted input sign-in password handling never show the password matches nfr a password is never shown. ASM-03 status accepted-risk matches the assumptions table. |

Handover: **no**.

### Recommendation

**revise**

1. Candidate 1 is handover no: V4 fails because the summary still says PDC-37 is an engineering decision for design, while nfr Security and the PDC-37 chosen text now reject empty email or email without @ and never show a password. (candidate 1, rows: V4)
2. R7a now passes: sign-in email is rejected when empty or missing @, and a password is never shown. (candidate 1, rows: R7a)
3. R8 now passes: kill assumption ASM-03 is accepted-risk as a release bet, with the meal booking record as the signal that shows it false. (candidate 1, rows: R8)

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
      "failed": ["R7a", "R8"],
      "candidate": 1,
      "consistency": false
    }
  ],
  "escalation": null,
  "consistency": false,
  "context_gaps": {"1": 0, "2": 0},
  "judge": {
    "mode": "sub-agent",
    "brief": "Run /run-readiness INIT-HF-001 in the repo at /home/ubuntu/hf/healthy-foods-meta. Read only the files your read scope allows; you have no other context."
  },
  "read": [
    "brief",
    "docs/outline/INIT-HF-001.md",
    "docs/prd/INIT-HF-001/1.md",
    "docs/prd/INIT-HF-001/2.md",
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
    "prayog-skills/references/sources.md",
    "prayog-skills/references/stop.md"
  ],
  "sources": [
    {"artifact": "prd-candidate", "repo": "nirman-box/healthy-foods-meta", "path": "docs/prd/INIT-HF-001/1.md", "commit": "ad451b96c93205e8b6d81f332a21a900f0025108", "status": "unsigned"},
    {"artifact": "outline", "repo": "nirman-box/healthy-foods-meta", "path": "docs/outline/INIT-HF-001.md", "commit": "f8b969ea06192eaa1c046f1b67417068066647eb", "status": "unsigned"},
    {"artifact": "prd", "repo": "nirman-box/healthy-foods-meta", "path": "docs/prd/INIT-HF-001.md", "commit": "ad451b96c93205e8b6d81f332a21a900f0025108", "status": "missing"},
    {"artifact": "delphi-summary", "repo": "nirman-box/healthy-foods-meta", "path": "docs/delphi/INIT-HF-001.md", "commit": "7ff659e9c29e9e475248f0fdaace4cf77c15674c", "status": "unsigned"}
  ],
  "callouts": [
    {"source": "prd-candidate", "what": "candidate 1 is on initiative/INIT-HF-001 and is not signed on develop", "effect": "readiness judged the lane copy"},
    {"source": "outline", "what": "the outline is on initiative/INIT-HF-001 and is not signed on develop", "effect": "the candidate still cites that outline"},
    {"source": "prd", "what": "no promoted PRD exists at candidate-1", "effect": "the live PRD was not judged"},
    {"source": "delphi-summary", "what": "the Delphi summary is on initiative/INIT-HF-001 and is not signed on develop", "effect": "readiness judged the lane copy of the Delphi answers"}
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "no",
      "rows": {
        "R1": {"verdict": "PASS", "quote": "Job: a person who wants healthy meals on a repeating plan gets those meals without arranging each one (PDC-01: job is repeating healthy meals; evidence none; workaround cook, buy, or order one at a time). Budget: 8 weeks (PDC-06: appetite is 8 weeks)."},
        "R2": {"verdict": "PASS", "quote": "CAP-06 Count booked versus delivered, keep records, let admin create and remove meals, and let admin track orders, payments, and users; every REQ cites a CAP."},
        "R3": {"verdict": "PASS", "quote": "REQ-52 Admin creates a meal / Admin sees the meal they created / A run: admin creates a meal and reads it back."},
        "R4": {"verdict": "PASS", "quote": "REQ-13 The subscriber sees MSG-11 until 60 seconds, then MSG-12. REQ-21 until 5 minutes, then MSG-06 if unpaid."},
        "R5": {"verdict": "PASS", "quote": "REQ-55 Someone who is not admin tries to create or remove a meal: the action is refused and they see MSG-10. REQ-34 A subscriber signs up with email and signs in."},
        "R6": {"verdict": "PASS", "quote": "CTR-01 Provider Razorpay, Consumer healthy-foods. CTR-02 Provider healthy-foods-api, Consumer healthy-foods."},
        "R7": {"verdict": "PASS", "material": true, "quote": "Security: Sign-in email is rejected when empty or missing @; a password is never shown; a failed sign-in shows the failed-sign-in message (PDC-37). Migration N/A — no live product data to move; Rollback N/A — first release of this item."},
        "R7a": {"verdict": "PASS", "quote": "Sign-in email is rejected when empty or missing @; a password is never shown; a failed sign-in shows the failed-sign-in message (PDC-37). Admin-created meal names must be greater than 5 and less than 32 characters (PDC-43)."},
        "R7b": {"verdict": "PASS", "quote": "Admin-created meals stay while the meal exists; admin, the subscriber who books, and kitchen staff see them; basis meal fulfilment (PDC-42)."},
        "R8": {"verdict": "PASS", "quote": "ASM-03: 90% or fewer booked meals are delivered in the 8 weeks from first release — kill, evidence none. Confirm by PM, release. Status accepted-risk. Accepted as a release bet; the meal booking record will show it false."},
        "R9": {"verdict": "PASS", "quote": "Open questions: none."},
        "R10": {"verdict": "PASS", "quote": "Nutrition catalog and recommendations, because the job is receiving booked meals, not browsing foods."},
        "R11": {"verdict": "PASS", "quote": "REQ-37 The subscriber sees the address and pin they set; the delivery person sees that same address and pin and can reach the drop-off."},
        "R12": {"verdict": "PASS", "quote": "CAP-06 lets admin create and remove meals. JRN-05 Admin creates a meal and sees the meal they created. Discovered: Admin meal create and remove, and meal-plan transfer confirmation on removal — bring-in (PDC-39)."},
        "R13": {"verdict": "PASS", "quote": "Subscriber → healthy-foods; Meal booking record → healthy-foods-api."},
        "R14": {"verdict": "PASS", "quote": "JRN-05 1. First sign-up becomes admin. 2. Admin creates a meal and sees the meal they created. 3. Admin removes a meal, sees it removed, and sees MSG-15."},
        "R15": {"verdict": "PASS", "quote": "Count rules (Delphi Q5): booked count includes every meal booked for a slot in the window, including later cancelled meals. Threshold: more than 90% delivered. Window: 8 weeks from first release. Kill: fail if 90% or fewer booked meals delivered in 8 weeks (PDC-44)."},
        "R16": {"verdict": "PASS", "quote": "MSG-13 Sign-in did not succeed. You are not signed in. You can try signing in again. PDC-37: a failed sign-in shows the failed-sign-in message."},
        "R17": {"verdict": "PASS", "quote": "STA-01 booked; STA-02 ready; STA-03 cancelled; STA-04 delivered. Lifecycle create in, change in, retire in, dependency-lost in."},
        "R18": {"verdict": "PASS", "quote": "In: SCP-01 through SCP-13. Won't: nutrition catalog and recommendations. Admin meal create and remove — bring-in (PDC-39)."},
        "V1": {"verdict": "PASS", "severity": "none", "quote": "REQ-52 Admin sees the meal they created. REQ-37 the delivery person sees that same address and pin and can reach the drop-off."},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "Adjacent live PRDs: none."},
        "V3": {"verdict": "PASS", "severity": "none", "quote": "REQ-51 Some booked, cancelled, or delivered counts are missing — the partial-path condition names the missing counts."},
        "V4": {"verdict": "FAIL", "severity": "critical", "quote": "Summary: sign-in email and password handling is an engineering decision for design (PDC-37: sign-in email and password handling is an engineering decision for design). PDC-37 chosen: Reject empty email or email without @; never show a password; failed sign-in shows the failed-sign-in message. nfr: Sign-in email is rejected when empty or missing @; a password is never shown."},
        "V5": {"verdict": "PASS", "severity": "none", "quote": "lint prd PASS. Open questions: none."},
        "H1": {"verdict": "PASS", "severity": "none", "quote": "Untrusted input sign-in email handling reject an empty value or a value with no @ matches nfr Sign-in email is rejected when empty or missing @. ASM-03 status accepted-risk matches the assumptions table."}
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {"what": "booked meal and cancel or ready mark", "holds": true, "prose_id": "REQ-38", "quote": "Kitchen staff open a booked meal and see the meal admin created and the slot. REQ-08 mark ready. REQ-33 mark cancelled."},
        {"what": "ready meal and drop-off", "holds": true, "prose_id": "REQ-37", "quote": "The delivery person sees that same address and pin and can reach the drop-off."},
        {"what": "every order's status", "holds": true, "prose_id": "REQ-11", "quote": "Admin sees every order's status."},
        {"what": "diet profile", "holds": true, "prose_id": "PDC-33", "quote": "Kitchen sees the diet profile for meal preparation."},
        {"what": "payments and subscriptions tagged to users", "holds": true, "prose_id": "REQ-41", "quote": "Admin sees payments and subscriptions tagged to users."},
        {"what": "meal admin created", "holds": true, "prose_id": "REQ-03", "quote": "The subscriber sees the meal admin created and the slot. REQ-38 Kitchen staff see the meal admin created and the slot."}
      ],
      "data_checks": [
        {"data": "payment details", "to": "the application", "holds": true, "prose_id": "PDC-23", "quote": "Payment details stay in the application; Razorpay manages payment at the gateway; admin can track payments and subscriptions tagged to users."},
        {"data": "diet profile", "to": "the repeating plan", "holds": true, "prose_id": "PDC-24", "quote": "Diet profile kept on the repeating plan while the plan exists; seen by subscriber and kitchen staff; basis: meal preparation."},
        {"data": "booked ready cancelled delivered counts", "to": "meal booking record", "holds": true, "prose_id": "PDC-25", "quote": "Booked, ready, cancelled, delivered counts kept on the meal booking record; records are not deleted."},
        {"data": "drop-off address and location pin", "to": "the booked meal", "holds": true, "prose_id": "PDC-32", "quote": "Drop-off address and location pin kept for the booked meal; seen by the subscriber and the delivery person; basis: delivery."},
        {"data": "subscriptions tagged to users", "to": "the application", "holds": true, "prose_id": "PDC-35", "quote": "Subscriptions tagged to users kept; records are not deleted; seen by admin; basis: audit and support."},
        {"data": "sign-in email", "to": "the account", "holds": true, "prose_id": "PDC-38", "quote": "Sign-in email kept on the account while the account exists; seen by that actor and admin; basis: sign-in."},
        {"data": "admin-created meals", "to": "the meal list", "holds": true, "prose_id": "PDC-42", "quote": "Admin-created meals stay while the meal exists; admin, the subscriber who books, and kitchen staff see them; basis meal fulfilment."}
      ],
      "input_checks": [
        {"input": "diet profile", "holds": true, "prose_id": "PDC-26", "quote": "diet profile reject empty or over-long values."},
        {"input": "payment details", "holds": true, "prose_id": "PDC-26", "quote": "payment details stay in the application and are never shown raw."},
        {"input": "drop-off", "holds": true, "prose_id": "PDC-26", "quote": "drop-off address and pin must be present before the delivery person sees them."},
        {"input": "kitchen ready or cancelled mark", "holds": true, "prose_id": "PDC-26", "quote": "kitchen mark reject empty or over-long values."},
        {"input": "delivery delivered mark", "holds": true, "prose_id": "PDC-26", "quote": "delivery mark reject empty or over-long values."},
        {"input": "sign-in email", "holds": true, "prose_id": "PDC-37", "quote": "Sign-in email is rejected when empty or missing @; a password is never shown; a failed sign-in shows the failed-sign-in message."},
        {"input": "sign-in password", "holds": true, "prose_id": "PDC-37", "quote": "a password is never shown; a failed sign-in shows the failed-sign-in message."},
        {"input": "admin-created meal name", "holds": true, "prose_id": "PDC-43", "quote": "Admin-created meal names must be greater than 5 and less than 32 characters."}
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
  "regressions": [
    {"row": "V4", "changed": ["PDC-37"]}
  ],
  "recommend": {
    "action": "revise",
    "n": 1,
    "reasons": [
      {"id": "1", "text": "Candidate 1 is handover no: V4 fails because the summary still says PDC-37 is an engineering decision for design, while nfr Security and the PDC-37 chosen text now reject empty email or email without @ and never show a password.", "candidate": 1, "rows": ["V4"]},
      {"id": "2", "text": "R7a now passes: sign-in email is rejected when empty or missing @, and a password is never shown.", "candidate": 1, "rows": ["R7a"]},
      {"id": "3", "text": "R8 now passes: kill assumption ASM-03 is accepted-risk as a release bet, with the meal booking record as the signal that shows it false.", "candidate": 1, "rows": ["R8"]}
    ]
  },
  "handoff": {"stage": "run-readiness", "outcome": "findings"}
}
```
