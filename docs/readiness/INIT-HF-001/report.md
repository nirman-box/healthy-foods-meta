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

Stage `promoted`, round 4. The live PRD `docs/prd/INIT-HF-001.md` is judged after the owner fold of packet Q1. Candidates stay on disk and are not judged. Lint of the live PRD: PASS. Packet Q1 was a root scope-change: the provisional answer moved pause, skip, and custom diet profiles to a later phase; the owner answered A, keep this phase as scoped, including scope item SCP-05 and scope item SCP-06. Outline Q40 now has `carried_from` `decisions Q1` and records that owner answer. The live PRD now has decision PDC-74, `source_stage` owner, `q` Q1: keep this phase as scoped, including SCP-05 and SCP-06. The live PRD still carries scope item SCP-01 through scope item SCP-13, including pause, skip, and custom diet profiles. The changed root is folded, and the promoted PRD matches the outline. The rows are handover yes. Next step: handover. Fold follows.

## impact

A subscriber starts a repeating plan, books a meal admin created, pays, pauses or skips, sets a diet profile, sets a drop-off, and cancels before the cancel timeline. Kitchen staff mark a booked meal ready or cancelled. A delivery person delivers a ready meal. Admin tracks every order and creates or removes meals. Payment goes through Razorpay. The kill is 90% or fewer booked meals delivered in 8 weeks. Count rules keep cancelled meals in the booked count, count a late handover as delivered, and leave future slots out until they pass. Admin-created meals stay while the meal exists. Meal names are greater than 5 and less than 32 characters. Sign-in email is rejected when empty or missing @; a password is never shown.

## grounding

Catalogue seams only, never as-built:

- healthy-foods — subscriber, kitchen, delivery, and admin actions on the plan and the booked meal
- healthy-foods-api — meal booking record and counts
- Razorpay — outside party for payment at the gateway

## questions

The questions log keeps Q1–Q23. Settled answers were not asked again. This round asked nothing: the live PRD has no open question, no open assumption, and no pending owner decision. The owner resolved the decision packet. Packet Q1 changed a root; outline Q40 carries that answer with `carried_from` `decisions Q1`. The live PRD now records that keep as decision PDC-74, `source_stage` owner, `q` Q1. Packet Q2–Q7 kept the provisional kill, success, guardrail, and count-rule answers. Review Q8 kept decision PDC-05. Review Q10 kept assumption ASM-03 as accepted-risk until release. Packet Q9 kept promote of candidate 1. No answer was invented.

## eval

Score of the promoted PRD `docs/prd/INIT-HF-001.md` against the outline that carries packet Q1. Lint of the live PRD: PASS. Lint of candidate 1: PASS. Candidates are not judged at this stage. From round 3, rows whose text nobody touched keep last round's verdict. The live PRD change this round is decision PDC-74. Outline Q40 carries packet Q1; the live PRD scope words still match.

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
| R15 | PASS | Count rules: booked count includes every meal booked for a slot in the window, including later cancelled meals. Threshold: more than 90% delivered. Window: 8 weeks from first release. Guardrail: cancelled booked meals stay under 10%. Kill: fail if 90% or fewer booked meals delivered in 8 weeks (PDC-44). |
| R16 | PASS | MSG-13 Sign-in did not succeed. You are not signed in. You can try signing in again. PDC-37: a failed sign-in shows the failed-sign-in message. |
| R17 | PASS | STA-01 booked; STA-02 ready; STA-03 cancelled; STA-04 delivered. Lifecycle create in, change in, retire in, dependency-lost in. |
| R18 | PASS | In: SCP-01 through SCP-13, including SCP-05 pause or skip a week and SCP-06 custom diet profiles. Won't: nutrition catalog and recommendations. PDC-74: Keep this phase as scoped, including SCP-05 and SCP-06. Outline Q40: keep this phase as scoped, including pause, skip, and custom diet profiles. Outline Q40 carried_from decisions Q1. Later on the outline: none. |

Material FAIL count: 0.

### Pass 2 — consistency

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | PASS | none | REQ-52 Admin sees the meal they created. REQ-37 the delivery person sees that same address and pin and can reach the drop-off. |
| V2 | PASS | none | Adjacent live PRDs: none. `docs/prd/` holds no other live PRD. |
| V3 | PASS | none | REQ-51 Some booked, cancelled, or delivered counts are missing — the partial-path condition names the missing counts. REQ-02 The subscriber sees the plan paused. |
| V4 | PASS | none | Summary: sign-in email is rejected when empty or missing @ and a password is never shown (PDC-37). PDC-37 chosen: Reject empty email or email without @; never show a password; failed sign-in shows the failed-sign-in message. nfr: Sign-in email is rejected when empty or missing @; a password is never shown. PDC-74 chosen: Keep this phase as scoped, including SCP-05 and SCP-06. |
| V5 | PASS | none | lint prd PASS. Open questions: none. REQ-52 Admin creates a meal. PDC-74 source owner Q1. |

Critical count: 0.

### Pass 3 — honesty

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | PASS | none | Summary PDC-37: reject empty email or email without @; never show a password. Untrusted input sign-in email handling reject an empty value or a value with no @ matches nfr Sign-in email is rejected when empty or missing @. Untrusted input sign-in password handling never show the password matches nfr a password is never shown. ASM-03 status accepted-risk matches the assumptions table. Scope in SCP-01 through SCP-13, including SCP-05 and SCP-06, matches outline Q40. PDC-74 chosen keep this phase as scoped, including SCP-05 and SCP-06, matches the scope table. |

Handover: **yes**.

### Recommendation

**handover**

1. Packet Q1 is a root scope-change. The owner answered A: keep this phase as scoped, including scope item SCP-05 and scope item SCP-06. Outline Q40 carries that answer with `carried_from` `decisions Q1`. The live PRD now folds it as decision PDC-74, `source_stage` owner, `q` Q1, and still carries scope item SCP-01 through scope item SCP-13. The changed root is folded, and the promoted PRD matches the outline. (rows: R18)
2. The promoted PRD rows are handover yes: lint of the live PRD is PASS, material FAIL count is 0, and Critical count is 0. (rows: R1, V4, H1, R18)
3. Packet Q2–Q7 kept the provisional kill, success, guardrail, and count-rule answers. Review Q8 kept decision PDC-05. Review Q10 kept assumption ASM-03 as accepted-risk. Those answers are not roots. (rows: R15, R8)

## manifest

```json
{
  "id": "INIT-HF-001",
  "stage": "promoted",
  "round": 4,
  "history": [
    {"round": 1, "action": "reshape", "failed": [], "candidate": "promoted", "consistency": false},
    {"round": 2, "action": "reshape", "failed": [], "candidate": "promoted", "consistency": false},
    {"round": 3, "action": "reshape", "failed": [], "candidate": "promoted", "consistency": false}
  ],
  "escalation": null,
  "consistency": false,
  "context_gaps": {"1": 0, "2": 0, "3": 0, "4": 0},
  "judge": {
    "mode": "sub-agent",
    "brief": "Run /run-readiness INIT-HF-001 in the repo at /home/ubuntu/hf/healthy-foods-meta. Read only the files your read scope allows; you have no other context."
  },
  "read": [
    "brief",
    "docs/outline/INIT-HF-001.md",
    "docs/prd/INIT-HF-001.md",
    "docs/prd/INIT-HF-001/1.md",
    "docs/prd/INIT-HF-001/2.md",
    "docs/readiness/INIT-HF-001/questions.md",
    "docs/readiness/INIT-HF-001/report.md",
    "docs/readiness/INIT-HF-001/decisions.md",
    "docs/readiness/INIT-HF-001/evaluation.md",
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
    {"artifact": "prd-candidate", "repo": "nirman-box/healthy-foods-meta", "path": "docs/prd/INIT-HF-001/1.md", "commit": "4c3b1773d1e54379c7e3166fdd3a6cd8f5027a03", "status": "unsigned"},
    {"artifact": "outline", "repo": "nirman-box/healthy-foods-meta", "path": "docs/outline/INIT-HF-001.md", "commit": "a3b6df96608f511edb7f33e6c22132365cf584af", "status": "unsigned"},
    {"artifact": "prd", "repo": "nirman-box/healthy-foods-meta", "path": "docs/prd/INIT-HF-001.md", "commit": "4df9737fa96fdfacd66e615a420f10b6fb897278", "status": "unsigned"},
    {"artifact": "delphi-summary", "repo": "nirman-box/healthy-foods-meta", "path": "docs/delphi/INIT-HF-001.md", "commit": "7ff659e9c29e9e475248f0fdaace4cf77c15674c", "status": "unsigned"}
  ],
  "callouts": [
    {"source": "prd-candidate", "what": "candidate 1 is on initiative/INIT-HF-001 and is not signed on develop", "effect": "the promoted PRD was judged; candidate 1 stayed on disk and was not judged"},
    {"source": "outline", "what": "the outline is on initiative/INIT-HF-001 and is not signed on develop", "effect": "the live PRD still cites that outline; outline Q40 carries packet Q1 and records the owner keep of SCP-05 and SCP-06"},
    {"source": "prd", "what": "the promoted PRD is on initiative/INIT-HF-001 and is not signed on develop", "effect": "readiness judged the lane copy after the owner fold of packet Q1 as PDC-74"},
    {"source": "delphi-summary", "what": "the Delphi summary is on initiative/INIT-HF-001 and is not signed on develop", "effect": "the live PRD still carries the Delphi answers"}
  ],
  "candidates": [
    {
      "n": 1,
      "handover": "yes",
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
        "R15": {"verdict": "PASS", "quote": "Count rules: booked count includes every meal booked for a slot in the window, including later cancelled meals. Threshold: more than 90% delivered. Window: 8 weeks from first release. Kill: fail if 90% or fewer booked meals delivered in 8 weeks (PDC-44)."},
        "R16": {"verdict": "PASS", "quote": "MSG-13 Sign-in did not succeed. You are not signed in. You can try signing in again. PDC-37: a failed sign-in shows the failed-sign-in message."},
        "R17": {"verdict": "PASS", "quote": "STA-01 booked; STA-02 ready; STA-03 cancelled; STA-04 delivered. Lifecycle create in, change in, retire in, dependency-lost in."},
        "R18": {"verdict": "PASS", "quote": "In: SCP-01 through SCP-13, including SCP-05 pause or skip a week and SCP-06 custom diet profiles. Won't: nutrition catalog and recommendations. PDC-74: Keep this phase as scoped, including SCP-05 and SCP-06. Outline Q40: keep this phase as scoped, including pause, skip, and custom diet profiles. Outline Q40 carried_from decisions Q1."},
        "V1": {"verdict": "PASS", "severity": "none", "quote": "REQ-52 Admin sees the meal they created. REQ-37 the delivery person sees that same address and pin and can reach the drop-off."},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "Adjacent live PRDs: none."},
        "V3": {"verdict": "PASS", "severity": "none", "quote": "REQ-51 Some booked, cancelled, or delivered counts are missing — the partial-path condition names the missing counts."},
        "V4": {"verdict": "PASS", "severity": "none", "quote": "Summary: sign-in email is rejected when empty or missing @ and a password is never shown (PDC-37: reject empty email or email without @; never show a password; failed sign-in shows the failed-sign-in message). PDC-37 chosen: Reject empty email or email without @; never show a password; failed sign-in shows the failed-sign-in message. nfr: Sign-in email is rejected when empty or missing @; a password is never shown. PDC-74 chosen: Keep this phase as scoped, including SCP-05 and SCP-06."},
        "V5": {"verdict": "PASS", "severity": "none", "quote": "lint prd PASS. Open questions: none. PDC-74 source owner Q1."},
        "H1": {"verdict": "PASS", "severity": "none", "quote": "Summary PDC-37: reject empty email or email without @; never show a password. Untrusted input sign-in email handling reject an empty value or a value with no @ matches nfr Sign-in email is rejected when empty or missing @. ASM-03 status accepted-risk matches the assumptions table. Scope in SCP-01 through SCP-13 matches outline Q40. PDC-74 chosen keep this phase as scoped, including SCP-05 and SCP-06, matches the scope table."}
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
  "recommend": {
    "action": "handover",
    "reasons": [
      {"id": "1", "text": "Packet Q1 is a root scope-change. The owner answered A: keep this phase as scoped, including scope item SCP-05 and scope item SCP-06. Outline Q40 carries that answer with carried_from decisions Q1. The live PRD now folds it as decision PDC-74, source_stage owner, q Q1, and still carries scope item SCP-01 through scope item SCP-13. The changed root is folded, and the promoted PRD matches the outline.", "rows": ["R18"]},
      {"id": "2", "text": "The promoted PRD rows are handover yes: lint of the live PRD is PASS, material FAIL count is 0, and Critical count is 0.", "rows": ["R1", "V4", "H1", "R18"]},
      {"id": "3", "text": "Packet Q2-Q7 kept the provisional kill, success, guardrail, and count-rule answers. Review Q8 kept decision PDC-05. Review Q10 kept assumption ASM-03 as accepted-risk. Those answers are not roots.", "rows": ["R15", "R8"]}
    ]
  },
  "handoff": {"stage": "run-readiness", "outcome": "pass"}
}
```
