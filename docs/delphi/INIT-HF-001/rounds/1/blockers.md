# Key blockers — INIT-HF-001, round 1

Extracted from PRD candidate 1 after the outline reshape. No blocking OPQ remains.

| ID | Title | Kind | PM-authority |
|---|---|---|---|
| ASM-03 | 90% or fewer booked meals delivered in 8 weeks from first release | kill assumption | yes |
| PDC-44 | Kill line set on reshape: fail if 90% or fewer booked meals are delivered in 8 weeks | kill line | yes |
| PDC-04 | Success: more than 90% of booked meals delivered in 8 weeks | success threshold | yes |
| PDC-05 | Guardrail: cancelled booked meals stay under 10% in those 8 weeks | guardrail | yes |

Advisory (not in the denominator): sign-in email and password handling left to design (PDC-37); Razorpay as payment gateway (CTR-01); meal booking record on healthy-foods-api (CTR-02).
