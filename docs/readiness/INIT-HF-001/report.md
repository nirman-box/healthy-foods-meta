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

Stage `candidate-1`, round 1. Candidate 1 was lint-clean. Round 1 asked Q1–Q14. Root answers Q1, Q2, Q3, Q5, and Q14 apply to candidate 1. Next step: revise candidate 1.

## impact

A subscriber starts a repeating plan, books, pays, pauses or skips, sets a diet profile, and cancels before the cancel timeline. Kitchen staff mark a booked meal ready or cancelled. A delivery person delivers a ready meal. Admin tracks every order. Payment goes to a payment gateway. This round brought in sign-in, drop-off, meal identity, and sharing meal lifecycle with the subscriber. Candidate 1 does not yet carry those answers.

## grounding

Catalogue seams only, never as-built:

- healthy-foods — subscriber, kitchen, delivery, and admin actions on the plan and the booked meal
- healthy-foods-api — meal booking record and counts
- payment gateway — outside party for payment details; the PM named Razorpay

## questions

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

Blind score of candidate 1. Lint of the candidate: PASS. Answers are not yet in the candidate.

### Pass 1 — delivery bar

| ID | Verdict | Quote |
|---|---|---|
| R1 | PASS | Job: a person who wants healthy meals on a repeating plan gets those meals without arranging each one (outline Q1 — Problem evidence). |
| R2 | PASS | CAP-01 Start and keep a repeating plan; every REQ cites a CAP. |
| R3 | PASS | REQ-01 The subscriber sees the plan they started / A run: start a plan and read it back. |
| R4 | FAIL | REQ-13 The subscriber sees MSG-11 until the wait bound, then MSG-12 — candidate bound is still OPQ-09. Q10 settled 60 seconds and 5 minutes for payment. |
| R5 | PASS | REQ-17 The change is refused and they see MSG-10. |
| R6 | FAIL | CTR-01 Consumer plan payment; CTR-02 Provider meal booking record, Consumer success count and admin. |
| R7 | PASS | Security specified; Migration N/A — no live product data to move; Rollback N/A. |
| R7a | FAIL | Untrusted inputs handling waits on OPQ-08. Q9 settled handling. |
| R7b | FAIL | Retention and basis wait on OPQ-05, OPQ-06, OPQ-07. Drop-off is not a declared data flow. Q6–Q8 settled retention. |
| R8 | FAIL | ASM-03 is the kill assumption, still open on the candidate. Q4 closed it refuted. Outline kitchen-and-delivery-roles assumption is not an ASM. |
| R9 | PASS | OPQ-01 Bring actor sign-in into this item, cut it, or leave it later? owner PM, blocking true. |
| R10 | PASS | Nutrition catalog and recommendations, because the job is receiving booked meals, not browsing foods. |
| R11 | FAIL | REQ-18 the plan store is unavailable. |
| R12 | PASS | Discovered: actor sign-in OPQ-01; drop-off OPQ-02; meal identity OPQ-03; subscriber notice OPQ-04. |
| R13 | PASS | Subscriber → healthy-foods; meal booking record → healthy-foods-api. |
| R14 | FAIL | JRN-04 Delivery person opens ready meals and sees the ready meal and drop-off (REQ-09). |
| R15 | PASS | Counted thing: meals booked versus meals delivered. Threshold: more than 90% delivered. Window: 8 weeks from first release. |
| R16 | FAIL | Wording waits on OPQ-10. Q11 settled wording. |
| R17 | PASS | STA-01 booked; STA-04 delivered. Lifecycle create in, change in, retire in, dependency-lost in. |
| R18 | FAIL | Discovered surface named with OPQ-01 to OPQ-04, not decided on the candidate. Q1–Q3 and Q14 decided it. |

Material FAIL count: 10.

### Pass 2 — consistency

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| V1 | FAIL | should-fix | REQ-18 the plan store is unavailable. |
| V2 | PASS | none | Adjacent live PRDs: none. |
| V3 | FAIL | critical | REQ-08 The meal is ready (STA-02) or cancelled (STA-03). |
| V4 | FAIL | critical | Manifest waiting bound `30 s` while nfr says the bound in OPQ-09. |
| V5 | FAIL | should-fix | Job cites outline Q1; summary cites outline Q9. |

Critical count: 3 (V3, V4, H1).

### Pass 3 — honesty

| ID | Verdict | Severity | Quote |
|---|---|---|---|
| H1 | FAIL | critical | REQ-13 until the wait bound; manifest waiting bound 30 s. Diet profile seen by kitchen staff is not in exposures. |

Handover: **no**.

### Recommendation

**revise** candidate 1

1. Answered root questions Q1, Q2, Q3, Q5, and Q14 apply to candidate 1 and are not yet decisions in it. (candidate 1)
2. Candidate 1 is handover no: material FAILs on R4, R6, R7a, R7b, R8, R11, R14, R16, R18 and Critical V3, V4, H1. (rows: R4, R6, R7a, R7b, R8, R11, R14, R16, R18, V3, V4, H1)
3. Q4 closed kill assumption ASM-03 refuted; Q5 chose no replacement this round. (candidate 1, R8)

## manifest

```json
{
  "id": "INIT-HF-001",
  "stage": "candidate-1",
  "round": 1,
  "history": [],
  "escalation": null,
  "consistency": false,
  "judge": {
    "mode": "sub-agent",
    "brief": "Run /run-readiness INIT-HF-001 in the repo at /Users/ankitverma/Development/experiments/test-apps/healthy-foods-meta. Read only the files your read scope allows; you have no other context."
  },
  "read": [
    "brief",
    "docs/outline/INIT-HF-001.md",
    "docs/prd/INIT-HF-001/1.md",
    "docs/readiness/INIT-HF-001/questions.md",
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
    {"artifact": "prd-candidate", "repo": "nirman-box/healthy-foods-meta", "path": "docs/prd/INIT-HF-001/1.md", "commit": "c24b8cfe5f9498335a68a01cae60b508e063da3b", "status": "unsigned"},
    {"artifact": "outline", "repo": "nirman-box/healthy-foods-meta", "path": "docs/outline/INIT-HF-001.md", "commit": "5cfdd3535a08f59b75b08b928f429a787f3c6df8", "status": "unsigned"},
    {"artifact": "prd", "repo": "nirman-box/healthy-foods-meta", "path": "docs/prd/INIT-HF-001.md", "commit": "c24b8cfe5f9498335a68a01cae60b508e063da3b", "status": "missing"}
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
        "R1": {"verdict": "PASS", "quote": "Job: a person who wants healthy meals on a repeating plan gets those meals without arranging each one (outline Q1 — Problem evidence)."},
        "R2": {"verdict": "PASS", "quote": "CAP-01 Start and keep a repeating plan; every REQ cites a CAP."},
        "R3": {"verdict": "PASS", "quote": "REQ-01 The subscriber sees the plan they started / A run: start a plan and read it back."},
        "R4": {"verdict": "FAIL", "quote": "REQ-13 The subscriber sees MSG-11 until the wait bound, then MSG-12."},
        "R5": {"verdict": "PASS", "quote": "REQ-17 The change is refused and they see MSG-10."},
        "R6": {"verdict": "FAIL", "quote": "CTR-01 Consumer plan payment; CTR-02 Provider meal booking record, Consumer success count and admin."},
        "R7": {"verdict": "PASS", "material": true, "quote": "Security specified; Migration N/A — no live product data to move; Rollback N/A — first release of this item."},
        "R7a": {"verdict": "FAIL", "quote": "Untrusted inputs: diet profile, payment details, drop-off, kitchen marks, delivery marks — handling waits on OPQ-08."},
        "R7b": {"verdict": "FAIL", "quote": "Payment details from subscriber to payment gateway; retention and basis wait on OPQ-05. Drop-off is rendered to the delivery person and is not a declared data flow."},
        "R8": {"verdict": "FAIL", "quote": "ASM-03 is the kill assumption. Q4 closed it refuted. Outline assumption on kitchen and delivery roles is not carried as an ASM."},
        "R9": {"verdict": "PASS", "quote": "OPQ-01 Bring actor sign-in into this item, cut it, or leave it later? owner PM, blocking true."},
        "R10": {"verdict": "PASS", "quote": "Nutrition catalog and recommendations, because the job is receiving booked meals, not browsing foods."},
        "R11": {"verdict": "FAIL", "quote": "REQ-18 the plan store is unavailable."},
        "R12": {"verdict": "PASS", "quote": "Discovered: actor sign-in OPQ-01; drop-off OPQ-02; meal identity OPQ-03; subscriber notice OPQ-04."},
        "R13": {"verdict": "PASS", "quote": "Subscriber → healthy-foods; meal booking record → healthy-foods-api."},
        "R14": {"verdict": "FAIL", "quote": "JRN-04 Delivery person opens ready meals and sees the ready meal and drop-off (REQ-09)."},
        "R15": {"verdict": "PASS", "quote": "Counted thing: meals booked versus meals delivered. Threshold: more than 90% delivered. Window: 8 weeks from first release."},
        "R16": {"verdict": "FAIL", "quote": "Wording waits on OPQ-10. REQ-13 until the wait bound, then MSG-12."},
        "R17": {"verdict": "PASS", "quote": "STA-01 booked; STA-02 ready; STA-03 cancelled; STA-04 delivered. Lifecycle create in, change in, retire in, dependency-lost in."},
        "R18": {"verdict": "FAIL", "quote": "Discovered: Actor sign-in OPQ-01; drop-off OPQ-02; meal identity OPQ-03; subscriber notice OPQ-04."},
        "V1": {"verdict": "FAIL", "severity": "should-fix", "quote": "REQ-18 the plan store is unavailable."},
        "V2": {"verdict": "PASS", "severity": "none", "quote": "Adjacent live PRDs: none."},
        "V3": {"verdict": "FAIL", "severity": "critical", "quote": "REQ-08 The meal is ready (STA-02) or cancelled (STA-03)."},
        "V4": {"verdict": "FAIL", "severity": "critical", "quote": "waiting bound 30 s in the manifest; nfr Performance: after the bound in OPQ-09."},
        "V5": {"verdict": "FAIL", "severity": "should-fix", "quote": "Job: … (outline Q1 — Problem evidence)."},
        "H1": {"verdict": "FAIL", "severity": "critical", "quote": "REQ-13 until the wait bound; manifest waiting bound 30 s. Diet profile seen by kitchen staff is not in exposures."}
      },
      "adjacent_checks": [],
      "exposure_checks": [
        {"what": "booked meal and cancel or ready mark", "holds": true, "prose_id": "PDC-10", "quote": "Kitchen staff: see the booked meal, mark it ready or cancelled."},
        {"what": "ready meal and drop-off", "holds": true, "prose_id": "PDC-10", "quote": "Delivery person: see the ready meal and drop-off, mark delivered."},
        {"what": "every order's status", "holds": true, "prose_id": "PDC-10", "quote": "Admin: see every order's status."}
      ],
      "data_checks": [
        {"data": "payment details", "to": "payment gateway", "holds": true, "prose_id": "PDC-11", "quote": "Payment details from subscriber to payment gateway; seen by payment gateway and subscriber."},
        {"data": "diet profile", "to": "the repeating plan", "holds": true, "prose_id": "PDC-11", "quote": "Diet profile kept on the repeating plan; seen by subscriber and kitchen staff."},
        {"data": "booked ready cancelled delivered counts", "to": "meal booking record", "holds": true, "prose_id": "PDC-11", "quote": "Booked, ready, cancelled, delivered counts kept on the meal booking record."}
      ],
      "input_checks": [
        {"input": "diet profile", "holds": true, "prose_id": "REQ-02", "quote": "A subscriber pauses or skips, or sets a diet profile. Handling waits on OPQ-08."},
        {"input": "payment details", "holds": true, "prose_id": "REQ-06", "quote": "Payment details go to the payment gateway. Handling waits on OPQ-08."},
        {"input": "drop-off", "holds": true, "prose_id": "REQ-09", "quote": "Delivery person sees the ready meal and drop-off. Handling waits on OPQ-08."},
        {"input": "kitchen ready or cancelled mark", "holds": true, "prose_id": "REQ-08", "quote": "Kitchen staff mark a booked meal ready or cancelled. Handling waits on OPQ-08."},
        {"input": "delivery delivered mark", "holds": true, "prose_id": "REQ-09", "quote": "The delivery person hands over a ready meal. Handling waits on OPQ-08."}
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
      {"id": "1", "text": "Answered root questions Q1, Q2, Q3, Q5, and Q14 apply to candidate 1 and are not yet decisions in it.", "candidate": 1},
      {"id": "2", "text": "Candidate 1 is handover no: material FAILs and Critical V3, V4, H1.", "candidate": 1, "rows": ["R4", "R6", "R7a", "R7b", "R8", "R11", "R14", "R16", "R18", "V3", "V4", "H1"]},
      {"id": "3", "text": "Q4 closed kill assumption ASM-03 refuted; Q5 chose no replacement this round.", "candidate": 1, "rows": ["R8"]}
    ]
  },
  "handoff": {"stage": "run-readiness", "outcome": "findings"}
}
```
