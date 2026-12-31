---
contract-version: 3
skill: write-grounded-prd
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: nirman-box/healthy-foods-meta
role: product-manager
lane: pm
act: author
---

# PRD — INIT-HF-001 — Grounded

## summary

A subscriber receives booked healthy meals on a repeating plan.
Chosen shape: subscriber plans and pays; kitchen marks ready or cancelled; delivery person delivers; admin tracks orders (PDC-09: chosen shape is subscriber plans and pays; kitchen marks ready or cancelled; delivery person delivers; admin tracks orders).
Readiness round 1 brought in sign-in, drop-off, meal identity, and sharing the meal lifecycle with the subscriber (PDC-18: bring in actor sign-in; email now; social and mobile later, PDC-19: bring in drop-off; subscriber sets address and pin; delivery sees the same, PDC-20: bring in meal identity; kitchen sees the meal and the slot, PDC-31: share the meal lifecycle to the subscriber).
Readiness round 3: admin presets meals and creates or removes them; a removal needs admin transfer confirmation; sign-in email stays on the account; sign-in email is rejected when empty or missing @ and a password is never shown (PDC-36: admin presets meals, PDC-37: reject empty email or email without @; never show a password; failed sign-in shows the failed-sign-in message, PDC-38: keep sign-in email on the account while the account exists, PDC-39: bring in admin meal create and remove).
Adjacent live PRDs: none. Supersedes: none.
Closed assumptions: ASM-01: problem frequency, cost, and source are unknown — confirmed; ASM-02: the cancel timeline is currently 24 hours and the business can change it — closed with admin-set cancel timeline, default 24 hours.
Accepted risk: ASM-03: 90% or fewer booked meals are delivered in the 8 weeks from first release — kill, evidence none (outline Q38). Acting PM accepts this bet until release; the meal booking record will show it false.
Open questions: none.

## intent

This PRD exists so a subscriber can get healthy meals on a repeating plan without arranging each meal.
Today people cook, buy, or order meals one at a time (PDC-01: job is repeating healthy meals; evidence none; workaround cook, buy, or order one at a time).
After this item, a subscriber starts a plan, books, pays, and receives those meals; kitchen, delivery, and admin act on the orders they fulfil.

## job

Job: a person who wants healthy meals on a repeating plan gets those meals without arranging each one (PDC-01: job is repeating healthy meals; evidence none; workaround cook, buy, or order one at a time).

Shapes considered (PDC-08: shapes considered; PM added delivery, kitchen, and admin; PDC-09: chosen shape is subscriber plans and pays; kitchen marks ready or cancelled; delivery person delivers; admin tracks orders):
- Partner kitchens and riders fulfil a repeating plan without a dedicated subscriber place — not chosen.
- Subscriber plans and pays; kitchen marks ready or cancelled; delivery person delivers; admin tracks orders — chosen (PDC-09: chosen shape is subscriber plans and pays; kitchen marks ready or cancelled; delivery person delivers; admin tracks orders).
- no-build — not chosen.

Problem evidence: frequency unknown; cost unknown; source not given; evidence none. Workaround: people cook, buy, or order meals one at a time (PDC-01: job is repeating healthy meals; evidence none; workaround cook, buy, or order one at a time). ASM-01: problem frequency, cost, and source are unknown — confirmed.

## why-now

No trigger (PDC-02: no why-now trigger; harm is low if nothing ships). If nothing ships, a person who wants repeating healthy meals still cooks, buys, or orders each meal; harm is low, to that person.

## success-measure

Count rules (Delphi Q5): booked count includes every meal booked for a slot in the window, including later cancelled meals. Delivered means the delivery person marked delivered, including after the slot. Meals whose slot has not passed stay out of the rate until the slot passes. Cancelled meals also count on the guardrail.

Counted thing: meals booked versus meals delivered — a subscriber receiving a booked meal (PDC-04: success counts meals booked versus delivered, above 90%).
Threshold: more than 90% delivered.
Window: 8 weeks from first release.
Count lands in the meal booking record (CTR-02: healthy-foods-api records booked, ready, cancelled, and delivered; records are not deleted). Admin sees metrics sliced from those records; records are not deleted (PDC-25: do not delete meal booking records; dashboard slices metrics for admin).
Guardrail: cancelled booked meals stay under 10% of booked meals in those 8 weeks (PDC-05: success window 8 weeks, count lands in the meal booking record, cancelled under 10%).

## actors

- Subscriber: signs up with email and signs in; starts a plan, books a meal admin created, pays, pauses, skips, sets a diet profile, sets a drop-off address and pin, cancels before the cancel timeline, and sees the meal lifecycle (PDC-18: bring in actor sign-in; email now; social and mobile later, PDC-19: bring in drop-off; subscriber sets address and pin; delivery sees the same, PDC-31: share the meal lifecycle to the subscriber, PDC-36: admin presets meals).
- Kitchen staff: sign in after admin adds them; see the booked meal and slot, mark it ready or cancelled (PDC-18: bring in actor sign-in; email now; social and mobile later, PDC-20: bring in meal identity; kitchen sees the meal and the slot).
- Delivery person: signs in after admin adds them; see the ready meal, drop-off address and pin, mark delivered (PDC-18: bring in actor sign-in; email now; social and mobile later, PDC-19: bring in drop-off; subscriber sets address and pin; delivery sees the same).
- Admin: signs up; the first logged-in user is admin; adds kitchen and delivery users; creates and removes meals; confirms meal-plan transfer when a meal is removed; sets the cancel timeline; tracks orders, payments, and subscriptions tagged to users (PDC-18: bring in actor sign-in; email now; social and mobile later, PDC-23: payment details stay in the application; Razorpay manages gateway payment; admin tracks payments tagged to users, PDC-30: cancel timeline is admin configuration, default 24 hours, PDC-34: admin sees payments and subscriptions tagged to users, PDC-39: bring in admin meal create and remove).
- Payment gateway: Razorpay; the gateway provider manages payment at the gateway (PDC-23: payment details stay in the application; Razorpay manages gateway payment; admin tracks payments tagged to users).

## capabilities

| CAP | Capability | Journeys | Scope |
|---|---|---|---|
| CAP-01 | Start and keep a repeating plan, including pause, skip, diet profile, and subscriber sign-in | JRN-01: subscriber signs up, starts a plan, sets diet and drop-off, pays, and books a meal, JRN-02: subscriber pauses, skips, cancels inside or after the timeline, and sees the meal lifecycle | SCP-01: start a repeating healthy-meal plan, SCP-05: pause or skip a week, SCP-06: custom diet profiles, SCP-11: actor sign-in with email |
| CAP-02 | Book a meal admin created, name the meal and slot, cancel before the cancel timeline, and share the meal lifecycle with the subscriber | JRN-01: subscriber signs up, starts a plan, sets diet and drop-off, pays, and books a meal, JRN-02: subscriber pauses, skips, cancels inside or after the timeline, and sees the meal lifecycle | SCP-02: book meals against that plan, SCP-10: subscriber cancels before the cancel timeline |
| CAP-03 | Pay for the plan through Razorpay | JRN-01: subscriber signs up, starts a plan, sets diet and drop-off, pays, and books a meal | SCP-07: pay through a payment gateway |
| CAP-04 | Kitchen signs in, sees the meal and slot, and marks a meal ready or cancelled | JRN-03: admin adds kitchen staff; kitchen signs in, sees meal and slot, and marks ready or cancelled | SCP-08: kitchen marks a meal ready or cancelled |
| CAP-05 | Deliver a booked meal to the subscriber's drop-off | JRN-04: admin adds the delivery person; delivery signs in, sees the ready meal and drop-off, and marks delivered | SCP-03: deliver a booked meal, SCP-12: subscriber sets drop-off address and location pin |
| CAP-06 | Count booked versus delivered, keep records, let admin create and remove meals, and let admin track orders, payments, and users | JRN-05: first sign-up becomes admin; admin creates and removes meals, tracks orders, payments, sliced metrics, and the cancel timeline | SCP-04: count meals booked versus delivered, SCP-09: admin tracks orders, SCP-13: admin creates and removes meals, with transfer confirmation |

## requirements

| REQ | CAP | When | Observable result | Evidence |
|---|---|---|---|---|
| REQ-01 | CAP-01: start and keep a repeating plan, including pause, skip, diet profile, and subscriber sign-in | A subscriber starts a repeating healthy-meal plan | The subscriber sees the plan they started | A run: start a plan and read it back |
| REQ-02 | CAP-01: start and keep a repeating plan, including pause, skip, diet profile, and subscriber sign-in | A subscriber pauses the plan, then resumes it | The subscriber sees the plan paused, then sees the plan active again | A run: pause a plan, resume it, and read it back |
| REQ-03 | CAP-02: book a meal admin created, name the meal and slot, cancel before the cancel timeline, and share the meal lifecycle with the subscriber | A subscriber books a meal admin created for a slot | The meal is booked (STA-01: the subscriber has a meal on the plan for a slot) and the subscriber sees the meal admin created and the slot | A run: book a meal and read its state |
| REQ-04 | CAP-02: book a meal admin created, name the meal and slot, cancel before the cancel timeline, and share the meal lifecycle with the subscriber | A subscriber cancels before the cancel timeline | The meal is cancelled (STA-03: the meal will not be delivered) and the subscriber sees it | A run: cancel inside the timeline |
| REQ-05 | CAP-02: book a meal admin created, name the meal and slot, cancel before the cancel timeline, and share the meal lifecycle with the subscriber | A subscriber tries to cancel after the cancel timeline | The meal stays in its current state and the subscriber sees MSG-05: This meal can no longer be cancelled. You can pause or skip a later meal on the plan. | A run: cancel after the timeline |
| REQ-06 | CAP-03: pay for the plan through Razorpay | A subscriber pays for the plan | Payment details stay in the application, Razorpay takes the payment, and the subscriber sees payment accepted | A run against Razorpay |
| REQ-07 | CAP-03: pay for the plan through Razorpay | Payment fails or Razorpay is unavailable | The plan stays unpaid and the subscriber sees MSG-06: Payment did not go through. The plan is unpaid. You can try paying again. | A run with a failed payment |
| REQ-08 | CAP-04: kitchen signs in, sees the meal and slot, and marks a meal ready or cancelled | Kitchen staff mark a booked meal ready | The meal is ready (STA-02: kitchen has marked the meal ready) and kitchen staff see ready | A run: mark ready |
| REQ-09 | CAP-05: deliver a booked meal to the subscriber's drop-off | The delivery person hands over a ready meal | The meal is delivered (STA-04: the delivery person has handed the meal over) and the delivery person sees it | A run: mark delivered |
| REQ-10 | CAP-05: deliver a booked meal to the subscriber's drop-off | A ready meal is not handed over by its slot | The meal is not delivered; the miss is visible on the meal booking record | A run: leave a ready meal past its slot |
| REQ-11 | CAP-06: count booked versus delivered, keep records, let admin create and remove meals, and let admin track orders, payments, and users | Admin opens orders | Admin sees every order's status | A run: admin reads order status |
| REQ-12 | CAP-06: count booked versus delivered, keep records, let admin create and remove meals, and let admin track orders, payments, and users | A meal is booked, cancelled, or delivered | The meal booking record holds the booked, cancelled, and delivered counts; records are not deleted | A measurement of the meal booking record |
| REQ-13 | CAP-01: start and keep a repeating plan, including pause, skip, diet profile, and subscriber sign-in | A subscriber waits on a plan, pause, skip, or diet save | The subscriber sees MSG-11: Still working. Stay on this step. A save, mark, or read can take up to 60 seconds. A pay can take up to 5 minutes. until 60 seconds, then MSG-12: That did not finish. Try again. | A run that holds the save past 60 seconds |
| REQ-14 | CAP-04: kitchen signs in, sees the meal and slot, and marks a meal ready or cancelled | Kitchen staff have no booked meal to mark | Kitchen staff see MSG-07: There is no booked meal to mark. Check again when a subscriber books. | A run with no booked meals |
| REQ-15 | CAP-05: deliver a booked meal to the subscriber's drop-off | The delivery person has no ready meal | The delivery person sees MSG-08: There is no ready meal to deliver. Check again when kitchen marks a meal ready. | A run with no ready meals |
| REQ-16 | CAP-06: count booked versus delivered, keep records, let admin create and remove meals, and let admin track orders, payments, and users | Admin has no orders | Admin sees MSG-09: There are no orders yet. Check again after a subscriber books. | A run with no orders |
| REQ-17 | CAP-01: start and keep a repeating plan, including pause, skip, diet profile, and subscriber sign-in | Someone who is not the subscriber tries to change the plan | The change is refused and they see MSG-10: You cannot do that on this order. Use the action for your role. | A run as another actor |
| REQ-18 | CAP-01: start and keep a repeating plan, including pause, skip, diet profile, and subscriber sign-in | A plan, pause, skip, or diet save fails or the plan cannot be saved | The subscriber sees MSG-12: That did not finish. Try again. and can retry | A run with a failed plan save |
| REQ-19 | CAP-02: book a meal admin created, name the meal and slot, cancel before the cancel timeline, and share the meal lifecycle with the subscriber | A book or cancel fails or booking cannot be saved | The subscriber sees MSG-12: That did not finish. Try again. and the meal state does not change | A run with a failed book |
| REQ-20 | CAP-02: book a meal admin created, name the meal and slot, cancel before the cancel timeline, and share the meal lifecycle with the subscriber | A subscriber waits on a book or cancel | The subscriber sees MSG-11: Still working. Stay on this step. A save, mark, or read can take up to 60 seconds. A pay can take up to 5 minutes. until 60 seconds, then MSG-12: That did not finish. Try again. | A run that holds the book past 60 seconds |
| REQ-21 | CAP-03: pay for the plan through Razorpay | A subscriber waits on payment | The subscriber sees MSG-11: Still working. Stay on this step. A save, mark, or read can take up to 60 seconds. A pay can take up to 5 minutes. until 5 minutes, then MSG-06: Payment did not go through. The plan is unpaid. You can try paying again. if unpaid | A run that holds payment past 5 minutes |
| REQ-22 | CAP-04: kitchen signs in, sees the meal and slot, and marks a meal ready or cancelled | A ready or cancel mark fails or kitchen cannot reach meals | Kitchen staff see MSG-12: That did not finish. Try again. and the meal state does not change | A run with a failed kitchen mark |
| REQ-23 | CAP-04: kitchen signs in, sees the meal and slot, and marks a meal ready or cancelled | Kitchen staff wait on a mark | Kitchen staff see MSG-11: Still working. Stay on this step. A save, mark, or read can take up to 60 seconds. A pay can take up to 5 minutes. until 60 seconds, then MSG-12: That did not finish. Try again. | A run that holds the mark past 60 seconds |
| REQ-24 | CAP-05: deliver a booked meal to the subscriber's drop-off | A delivered mark fails or delivery cannot reach ready meals | The delivery person sees MSG-12: That did not finish. Try again. and the meal stays ready | A run with a failed delivered mark |
| REQ-25 | CAP-05: deliver a booked meal to the subscriber's drop-off | The delivery person waits on a delivered mark | The delivery person sees MSG-11: Still working. Stay on this step. A save, mark, or read can take up to 60 seconds. A pay can take up to 5 minutes. until 60 seconds, then MSG-12: That did not finish. Try again. | A run that holds the mark past 60 seconds |
| REQ-26 | CAP-06: count booked versus delivered, keep records, let admin create and remove meals, and let admin track orders, payments, and users | An admin read fails or the order list cannot be read | Admin sees MSG-12: That did not finish. Try again. | A run with a failed admin read |
| REQ-27 | CAP-06: count booked versus delivered, keep records, let admin create and remove meals, and let admin track orders, payments, and users | Admin waits on the order list | Admin sees MSG-11: Still working. Stay on this step. A save, mark, or read can take up to 60 seconds. A pay can take up to 5 minutes. until 60 seconds, then MSG-12: That did not finish. Try again. | A run that holds the read past 60 seconds |
| REQ-28 | CAP-02: book a meal admin created, name the meal and slot, cancel before the cancel timeline, and share the meal lifecycle with the subscriber | Someone who is not the subscriber tries to book or cancel the subscriber's meal | The action is refused and they see MSG-10: You cannot do that on this order. Use the action for your role. | A run as another actor on a booked meal |
| REQ-29 | CAP-03: pay for the plan through Razorpay | Someone who is not the subscriber tries to pay on the plan | The pay is refused and they see MSG-10: You cannot do that on this order. Use the action for your role. | A run as another actor paying |
| REQ-30 | CAP-04: kitchen signs in, sees the meal and slot, and marks a meal ready or cancelled | Someone who is not kitchen staff tries to mark a meal ready or cancelled | The mark is refused and they see MSG-10: You cannot do that on this order. Use the action for your role. | A run as a non-kitchen actor marking |
| REQ-31 | CAP-05: deliver a booked meal to the subscriber's drop-off | Someone who is not the delivery person tries to mark a meal delivered | The mark is refused and they see MSG-10: You cannot do that on this order. Use the action for your role. | A run as a non-delivery actor marking delivered |
| REQ-32 | CAP-06: count booked versus delivered, keep records, let admin create and remove meals, and let admin track orders, payments, and users | Someone who is not admin tries to see every order | The read is refused and they see MSG-10: You cannot do that on this order. Use the action for your role. | A run as a non-admin actor opening every order |
| REQ-33 | CAP-04: kitchen signs in, sees the meal and slot, and marks a meal ready or cancelled | Kitchen staff mark a booked meal cancelled | The meal is cancelled (STA-03: the meal will not be delivered) and kitchen staff see cancelled | A run: mark cancelled |
| REQ-34 | CAP-01: start and keep a repeating plan, including pause, skip, diet profile, and subscriber sign-in | A subscriber signs up with email and signs in | The subscriber sees they are signed in and can start a plan | A run: email sign-up and sign-in |
| REQ-35 | CAP-04: kitchen signs in, sees the meal and slot, and marks a meal ready or cancelled | Kitchen staff or the delivery person signs in after admin added them | They see they are signed in and can act on the meals they fulfil | A run: admin adds the user, then that user signs in |
| REQ-36 | CAP-06: count booked versus delivered, keep records, let admin create and remove meals, and let admin track orders, payments, and users | A person signs up with a requested role | That person receives the requested role, including subscriber on an empty store | A run: first sign-up with role subscriber stays subscriber |
| REQ-37 | CAP-05: deliver a booked meal to the subscriber's drop-off | A subscriber sets a drop-off address and location pin | The subscriber sees the address and pin they set; the delivery person sees that same address and pin and can reach the drop-off | A run: set drop-off and read it as delivery |
| REQ-38 | CAP-04: kitchen signs in, sees the meal and slot, and marks a meal ready or cancelled | Kitchen staff open a booked meal | Kitchen staff see the meal admin created and the slot | A run: kitchen reads meal and slot |
| REQ-39 | CAP-02: book a meal admin created, name the meal and slot, cancel before the cancel timeline, and share the meal lifecycle with the subscriber | A meal moves booked, ready, cancelled, or delivered | The subscriber sees that lifecycle state | A run: subscriber reads meal state after each move |
| REQ-40 | CAP-06: count booked versus delivered, keep records, let admin create and remove meals, and let admin track orders, payments, and users | Admin sets the cancel timeline | Cancel uses the admin value; the default is 24 hours | A run: change the timeline and cancel against it |
| REQ-41 | CAP-06: count booked versus delivered, keep records, let admin create and remove meals, and let admin track orders, payments, and users | Admin opens payments and subscriptions | Admin sees payments and subscriptions tagged to users | A run: admin reads a payment tagged to a user |
| REQ-42 | CAP-06: count booked versus delivered, keep records, let admin create and remove meals, and let admin track orders, payments, and users | Admin opens sliced metrics | Admin sees sliced metrics; the underlying records remain | A run: slice metrics and read a kept record |
| REQ-43 | CAP-01: start and keep a repeating plan, including pause, skip, diet profile, and subscriber sign-in | A subscriber skips a week | The subscriber sees that week skipped | A run: skip a week and read it back |
| REQ-44 | CAP-01: start and keep a repeating plan, including pause, skip, diet profile, and subscriber sign-in | A subscriber sets a diet profile | The subscriber sees the diet profile on the plan | A run: save a diet profile and read it back |
| REQ-45 | CAP-01: start and keep a repeating plan, including pause, skip, diet profile, and subscriber sign-in | A diet profile save lands and a pause save does not | The subscriber sees MSG-14: Diet profile saved. Pause was not saved. You can pause again. | A run: save diet, fail pause |
| REQ-46 | CAP-01: start and keep a repeating plan, including pause, skip, diet profile, and subscriber sign-in | Sign-in fails | The actor is not signed in and sees MSG-13: Sign-in did not succeed. You are not signed in. You can try signing in again. | A run with a failed sign-in |
| REQ-47 | CAP-02: book a meal admin created, name the meal and slot, cancel before the cancel timeline, and share the meal lifecycle with the subscriber | A cancel is recorded and the cancelled count is not updated | The subscriber sees the meal cancelled; admin sees the count catch-up still pending | A run: cancel and hold the count update |
| REQ-48 | CAP-03: pay for the plan through Razorpay | Razorpay takes payment and the plan is not marked paid | The subscriber sees MSG-06: Payment did not go through. The plan is unpaid. You can try paying again. and admin sees the mismatch | A run: gateway success, plan unpaid |
| REQ-49 | CAP-04: kitchen signs in, sees the meal and slot, and marks a meal ready or cancelled | A ready mark is recorded and the delivery list is not updated | Kitchen staff see ready; the delivery person still sees MSG-08: There is no ready meal to deliver. Check again when kitchen marks a meal ready. until the meal appears | A run: mark ready and hold the delivery list |
| REQ-50 | CAP-05: deliver a booked meal to the subscriber's drop-off | The meal is handed over and the delivered mark is not recorded | The meal stays ready (STA-02: kitchen has marked the meal ready); the miss stays visible on the meal booking record | A run: hand over without recording delivered |
| REQ-51 | CAP-06: count booked versus delivered, keep records, let admin create and remove meals, and let admin track orders, payments, and users | Some booked, cancelled, or delivered counts are missing | Admin sees which counts are missing | A run with a partial count |
| REQ-52 | CAP-06: count booked versus delivered, keep records, let admin create and remove meals, and let admin track orders, payments, and users | Admin creates a meal | Admin sees the meal they created | A run: admin creates a meal and reads it back |
| REQ-53 | CAP-06: count booked versus delivered, keep records, let admin create and remove meals, and let admin track orders, payments, and users | Admin removes a meal | Admin sees the meal removed and sees MSG-15: This meal is removed. Confirm transfer of the meal plan to a new meal plan. | A run: admin removes a meal |
| REQ-54 | CAP-06: count booked versus delivered, keep records, let admin create and remove meals, and let admin track orders, payments, and users | Admin confirms transfer of the meal plan to a new meal plan after a meal is removed | Admin sees the transfer confirmed | A run: confirm meal-plan transfer |
| REQ-55 | CAP-06: count booked versus delivered, keep records, let admin create and remove meals, and let admin track orders, payments, and users | Someone who is not admin tries to create or remove a meal | The action is refused and they see MSG-10: You cannot do that on this order. Use the action for your role. | A run as a non-admin actor creating a meal |
| REQ-56 | CAP-06: count booked versus delivered, keep records, let admin create and remove meals, and let admin track orders, payments, and users | Admin has no meals | Admin sees MSG-16: There are no meals yet. Create a meal before a subscriber books. | A run with no meals |
| REQ-57 | CAP-06: count booked versus delivered, keep records, let admin create and remove meals, and let admin track orders, payments, and users | A meal create, remove, or transfer fails | Admin sees MSG-12: That did not finish. Try again. and the meal list does not change | A run with a failed meal create |
| REQ-58 | CAP-06: count booked versus delivered, keep records, let admin create and remove meals, and let admin track orders, payments, and users | Admin waits on a meal create, remove, or transfer | Admin sees MSG-11: Still working. Stay on this step. A save, mark, or read can take up to 60 seconds. A pay can take up to 5 minutes. until 60 seconds, then MSG-12: That did not finish. Try again. | A run that holds the meal create past 60 seconds |
| REQ-59 | CAP-01: start and keep a repeating plan, including pause, skip, diet profile, and subscriber sign-in | A signed-in actor opens plan, meals, pay, admin, sign-in, or sign-up | The actor sees the food-delivery visual system: brand green, warm accent, cards, shared header, and WCAG AA contrast on the green buttons | A run: open each of those screens and read the visual system |

More than 3 requirements per capability on average is because pause, skip, diet, cancel-after-timeline, wait, error, empty, unauthorized, sign-in, drop-off, meal identity, lifecycle share, partial saves, and admin meal create, remove, and transfer are distinct observable results (PDC-16: keep one requirement per distinct observable result).

## journeys

| JRN | Steps | CAPs |
|---|---|---|
| JRN-01 | 1. Subscriber signs up with email and signs in, and sees they are signed in (REQ-34: a subscriber signs up with email and signs in, then sees they are signed in and can start a plan). 2. Subscriber starts a repeating plan and sees the plan (REQ-01: a subscriber starts a repeating healthy-meal plan and sees the plan they started). 3. Subscriber sets a diet profile and sees it on the plan (REQ-44: a subscriber sets a diet profile and sees the diet profile on the plan). 4. Subscriber sets a drop-off address and pin and sees the address and pin they set (REQ-37: a subscriber sets a drop-off address and location pin; the subscriber sees the address and pin they set; the delivery person sees that same address and pin and can reach the drop-off). 5. Subscriber pays through Razorpay and sees payment accepted (REQ-06: a subscriber pays for the plan; payment details stay in the application, Razorpay takes the payment, and the subscriber sees payment accepted, CTR-01: Razorpay takes payment for the repeating plan; payment details stay in the application). 6. Subscriber books a meal admin created for a slot and sees the meal and slot booked (REQ-03: a subscriber books a meal admin created for a slot; the meal is booked and the subscriber sees the meal admin created and the slot, STA-01: the subscriber has a meal on the plan for a slot). | CAP-01: start and keep a repeating plan, including pause, skip, diet profile, and subscriber sign-in, CAP-02: book a meal admin created, name the meal and slot, cancel before the cancel timeline, and share the meal lifecycle with the subscriber, CAP-03: pay for the plan through Razorpay, CAP-05: deliver a booked meal to the subscriber's drop-off |
| JRN-02 | 1. Subscriber pauses and sees the plan paused (REQ-02: a subscriber pauses the plan and sees the plan paused). 2. Subscriber skips a week and sees that week skipped (REQ-43: a subscriber skips a week and sees that week skipped). 3. Subscriber cancels a booked meal before the cancel timeline and sees it cancelled (REQ-04: a subscriber cancels before the cancel timeline; the meal is cancelled and the subscriber sees it, STA-03: the meal will not be delivered). 4. Subscriber tries to cancel after the timeline and sees MSG-05: This meal can no longer be cancelled. You can pause or skip a later meal on the plan. (REQ-05: a subscriber tries to cancel after the cancel timeline; the meal stays in its current state and the subscriber sees the cancel-after-timeline message). 5. Subscriber sees the meal lifecycle as it changes (REQ-39: a meal moves booked, ready, cancelled, or delivered, and the subscriber sees that lifecycle state). | CAP-01: start and keep a repeating plan, including pause, skip, diet profile, and subscriber sign-in, CAP-02: book a meal admin created, name the meal and slot, cancel before the cancel timeline, and share the meal lifecycle with the subscriber |
| JRN-03 | 1. Admin adds kitchen staff; kitchen staff sign in and see they are signed in (REQ-35: kitchen staff or the delivery person signs in after admin added them, then see they are signed in and can act on the meals they fulfil). 2. Kitchen staff open booked meals and see the meal admin created and the slot (REQ-38: kitchen staff open a booked meal and see the meal admin created and the slot). 3. Kitchen staff mark a meal ready and see ready (REQ-08: kitchen staff mark a booked meal ready; the meal is ready and kitchen staff see ready, STA-02: kitchen has marked the meal ready). 4. Kitchen staff mark a meal cancelled and see cancelled (REQ-33: kitchen staff mark a booked meal cancelled; the meal is cancelled and kitchen staff see cancelled, STA-03: the meal will not be delivered). | CAP-04: kitchen signs in, sees the meal and slot, and marks a meal ready or cancelled |
| JRN-04 | 1. Admin adds the delivery person; the delivery person signs in and sees they are signed in (REQ-35: kitchen staff or the delivery person signs in after admin added them, then see they are signed in and can act on the meals they fulfil). 2. Delivery person opens ready meals and sees the ready meal, drop-off address and pin (REQ-37: a subscriber sets a drop-off address and location pin; the subscriber sees the address and pin they set; the delivery person sees that same address and pin and can reach the drop-off). 3. Delivery person hands the meal over and marks delivered (REQ-09: the delivery person hands over a ready meal; the meal is delivered and the delivery person sees it, STA-04: the delivery person has handed the meal over). | CAP-05: deliver a booked meal to the subscriber's drop-off |
| JRN-05 | 1. First sign-up becomes admin and that person sees they are admin (REQ-36: the first person signs up and logs in, and that person sees they are admin). 2. Admin creates a meal and sees the meal they created (REQ-52: admin creates a meal and sees the meal they created). 3. Admin removes a meal, sees it removed, and sees MSG-15: This meal is removed. Confirm transfer of the meal plan to a new meal plan. (REQ-53: admin removes a meal; admin sees the meal removed and sees the transfer-confirmation message). 4. Admin confirms transfer of the meal plan to a new meal plan and sees the transfer confirmed (REQ-54: admin confirms transfer of the meal plan to a new meal plan after a meal is removed; admin sees the transfer confirmed). 5. Admin opens orders and sees every order's status (REQ-11: admin opens orders and sees every order's status). 6. Admin sees payments and subscriptions tagged to users (REQ-41: admin opens payments and subscriptions and sees payments and subscriptions tagged to users). 7. Admin sees sliced metrics from kept records (REQ-12: a meal is booked, cancelled, or delivered; the meal booking record holds those counts and records are not deleted, REQ-42: admin opens sliced metrics and sees sliced metrics; the underlying records remain, CTR-02: healthy-foods-api records booked, ready, cancelled, and delivered; records are not deleted). 8. Admin sets the cancel timeline (REQ-40: admin sets the cancel timeline; cancel uses the admin value, default 24 hours). | CAP-06: count booked versus delivered, keep records, let admin create and remove meals, and let admin track orders, payments, and users |

## negative-paths

| CAP | Path | REQ | Condition | Required behaviour | Why it matters |
|---|---|---|---|---|---|
| CAP-01 | error | REQ-18: a plan, pause, skip, or diet save fails or the plan cannot be saved; the subscriber sees the failure message and can retry | Plan save fails | Subscriber sees MSG-12: That did not finish. Try again. and can retry | A silent fail leaves the plan unknown |
| CAP-01 | empty | REQ-01: a subscriber starts a repeating healthy-meal plan and sees the plan they started | Subscriber has no plan yet | Subscriber can start a plan | The job starts here |
| CAP-01 | unavailable | REQ-18: a plan, pause, skip, or diet save fails or the plan cannot be saved; the subscriber sees the failure message and can retry | Plan cannot be saved | Subscriber sees MSG-12: That did not finish. Try again. | Pause and diet cannot be guessed |
| CAP-01 | waiting | REQ-13: a subscriber waits on a plan, pause, skip, or diet save and sees the wait message until 60 seconds, then the failure message | Plan save in flight | Subscriber sees MSG-11: Still working. Stay on this step. A save, mark, or read can take up to 60 seconds. A pay can take up to 5 minutes.; after 60 seconds it becomes MSG-12: That did not finish. Try again. | Waiting is not failure |
| CAP-01 | repeat | REQ-02: a subscriber pauses the plan and sees the plan paused | Subscriber pauses again | The plan shows paused | Repeat must not invent a second plan |
| CAP-01 | unauthorized | REQ-17: someone who is not the subscriber tries to change the plan; the change is refused and they see the unauthorized message | Another actor changes the plan | Refused; MSG-10: You cannot do that on this order. Use the action for your role. | Only the subscriber owns the plan |
| CAP-01 | partial | REQ-45: a diet profile save lands and a pause save does not; the subscriber sees the partial-save message | Diet profile saved, pause not saved | Subscriber sees MSG-14: Diet profile saved. Pause was not saved. You can pause again. | Partial save must be visible |
| CAP-02 | error | REQ-19: a book or cancel fails or booking cannot be saved; the subscriber sees the failure message and the meal state does not change | Book fails | Subscriber sees MSG-12: That did not finish. Try again. | A meal must not look booked when it is not |
| CAP-02 | empty | REQ-03: a subscriber books a meal admin created for a slot; the meal is booked and the subscriber sees the meal admin created and the slot | Plan has no meals booked | Subscriber can book a meal admin created | Empty is a start, not an error |
| CAP-02 | unavailable | REQ-19: a book or cancel fails or booking cannot be saved; the subscriber sees the failure message and the meal state does not change | Booking cannot be saved | Subscriber sees MSG-12: That did not finish. Try again. | Booking cannot be assumed |
| CAP-02 | waiting | REQ-20: a subscriber waits on a book or cancel and sees the wait message until 60 seconds, then the failure message | Book or cancel in flight | Subscriber sees MSG-11: Still working. Stay on this step. A save, mark, or read can take up to 60 seconds. A pay can take up to 5 minutes. until 60 seconds | Waiting is not a booked meal |
| CAP-02 | repeat | REQ-04: a subscriber cancels before the cancel timeline; the meal is cancelled and the subscriber sees it | Subscriber cancels an already cancelled meal | Meal stays cancelled (STA-03: the meal will not be delivered) | Repeat cancel must not reopen the meal |
| CAP-02 | unauthorized | REQ-28: someone who is not the subscriber tries to book or cancel the subscriber's meal; the action is refused and they see the unauthorized message | Another actor cancels the subscriber's meal | Refused; MSG-10: You cannot do that on this order. Use the action for your role. | Kitchen cancel is CAP-04: kitchen signs in, sees the meal and slot, and marks a meal ready or cancelled, not this path |
| CAP-02 | partial | REQ-47: a cancel is recorded and the cancelled count is not updated; the subscriber sees cancelled and admin sees the count catch-up still pending | Cancel recorded, count not updated | Subscriber sees cancelled; count catch-up is visible to admin | Guardrail count must not silently drop |
| CAP-03 | error | REQ-07: payment fails or Razorpay is unavailable; the plan stays unpaid and the subscriber sees the payment-failed message | Payment declined | Plan unpaid; MSG-06: Payment did not go through. The plan is unpaid. You can try paying again. | Subscriber must know pay failed |
| CAP-03 | empty | REQ-06: a subscriber pays for the plan; payment details stay in the application, Razorpay takes the payment, and the subscriber sees payment accepted | No payment started | Subscriber can start pay | Empty is unpaid, not failed |
| CAP-03 | unavailable | REQ-07: payment fails or Razorpay is unavailable; the plan stays unpaid and the subscriber sees the payment-failed message | Razorpay unavailable | Plan unpaid; MSG-06: Payment did not go through. The plan is unpaid. You can try paying again. | Dependency-lost is in scope |
| CAP-03 | waiting | REQ-21: a subscriber waits on payment and sees the wait message until 5 minutes, then the payment-failed message if unpaid | Payment in flight | Subscriber sees MSG-11: Still working. Stay on this step. A save, mark, or read can take up to 60 seconds. A pay can take up to 5 minutes. until 5 minutes, then MSG-06: Payment did not go through. The plan is unpaid. You can try paying again. if unpaid | Waiting is not paid |
| CAP-03 | repeat | REQ-06: a subscriber pays for the plan; payment details stay in the application, Razorpay takes the payment, and the subscriber sees payment accepted | Subscriber pays again after success | Second pay is refused; first pay stands | Double charge must not happen |
| CAP-03 | unauthorized | REQ-29: someone who is not the subscriber tries to pay on the plan; the pay is refused and they see the unauthorized message | Another actor pays on the plan | Refused; MSG-10: You cannot do that on this order. Use the action for your role. | Payment is the subscriber's |
| CAP-03 | partial | REQ-48: Razorpay takes payment and the plan is not marked paid; the subscriber sees the payment-failed message and admin sees the mismatch | Gateway took payment, plan not marked paid | Subscriber sees MSG-06: Payment did not go through. The plan is unpaid. You can try paying again. and admin sees the mismatch | Partial pay must be visible |
| CAP-04 | error | REQ-22: a ready or cancel mark fails or kitchen cannot reach meals; kitchen staff see the failure message and the meal state does not change | Ready or cancel mark fails | Kitchen staff see MSG-12: That did not finish. Try again. | A meal must not look ready when it is not |
| CAP-04 | empty | REQ-14: kitchen staff have no booked meal to mark and see the empty-kitchen message | No booked meal to mark | Kitchen staff see MSG-07: There is no booked meal to mark. Check again when a subscriber books. | Empty kitchen list is a real state |
| CAP-04 | unavailable | REQ-22: a ready or cancel mark fails or kitchen cannot reach meals; kitchen staff see the failure message and the meal state does not change | Kitchen cannot reach meals | Kitchen staff see MSG-12: That did not finish. Try again. | Marks cannot be assumed |
| CAP-04 | waiting | REQ-23: kitchen staff wait on a mark and see the wait message until 60 seconds, then the failure message | Mark in flight | Kitchen staff see MSG-11: Still working. Stay on this step. A save, mark, or read can take up to 60 seconds. A pay can take up to 5 minutes. until 60 seconds | Waiting is not ready |
| CAP-04 | repeat | REQ-08: kitchen staff mark a booked meal ready; the meal is ready and kitchen staff see ready | Kitchen marks ready twice | Meal stays ready (STA-02: kitchen has marked the meal ready) | Repeat mark must not skip delivery |
| CAP-04 | unauthorized | REQ-30: someone who is not kitchen staff tries to mark a meal ready or cancelled; the mark is refused and they see the unauthorized message | Subscriber marks ready | Refused; MSG-10: You cannot do that on this order. Use the action for your role. | Only kitchen marks ready |
| CAP-04 | partial | REQ-49: a ready mark is recorded and the delivery list is not updated; kitchen staff see ready and the delivery person still sees the empty-delivery message until the meal appears | Ready marked, delivery list not updated | Kitchen sees ready; delivery empty path still holds until the meal appears | Delivery must not miss a ready meal |
| CAP-05 | error | REQ-24: a delivered mark fails or delivery cannot reach ready meals; the delivery person sees the failure message and the meal stays ready | Delivered mark fails | Delivery person sees MSG-12: That did not finish. Try again. | A meal must not look delivered when it is not |
| CAP-05 | empty | REQ-15: the delivery person has no ready meal and sees the empty-delivery message | No ready meal | Delivery person sees MSG-08: There is no ready meal to deliver. Check again when kitchen marks a meal ready. | Empty run is a real state |
| CAP-05 | unavailable | REQ-24: a delivered mark fails or delivery cannot reach ready meals; the delivery person sees the failure message and the meal stays ready | Delivery cannot reach ready meals | Delivery person sees MSG-12: That did not finish. Try again. | Delivery cannot be assumed |
| CAP-05 | waiting | REQ-25: the delivery person waits on a delivered mark and sees the wait message until 60 seconds, then the failure message | Delivered mark in flight | Delivery person sees MSG-11: Still working. Stay on this step. A save, mark, or read can take up to 60 seconds. A pay can take up to 5 minutes. until 60 seconds | Waiting is not delivered |
| CAP-05 | repeat | REQ-09: the delivery person hands over a ready meal; the meal is delivered and the delivery person sees it | Delivery marks delivered twice | Meal stays delivered (STA-04: the delivery person has handed the meal over) | Repeat must not double-count |
| CAP-05 | unauthorized | REQ-31: someone who is not the delivery person tries to mark a meal delivered; the mark is refused and they see the unauthorized message | Kitchen marks delivered | Refused; MSG-10: You cannot do that on this order. Use the action for your role. | Only delivery marks delivered |
| CAP-05 | partial | REQ-50: the meal is handed over and the delivered mark is not recorded; the meal stays ready and the miss stays visible | Handed over, mark not recorded | Meal stays ready; miss stays visible | Success count depends on delivered |
| CAP-06 | error | REQ-57: a meal create, remove, or transfer fails; admin sees the failure message and the meal list does not change | Meal create fails | Admin sees MSG-12: That did not finish. Try again. | A meal must not look created when it is not |
| CAP-06 | empty | REQ-56: admin has no meals and sees the empty-meals message | No meals | Admin sees MSG-16: There are no meals yet. Create a meal before a subscriber books. | Empty meal list is a real state |
| CAP-06 | unavailable | REQ-26: an admin read fails or the order list cannot be read; admin sees the failure message | Order list cannot be read | Admin sees MSG-12: That did not finish. Try again. | Tracking cannot be assumed |
| CAP-06 | waiting | REQ-58: admin waits on a meal create, remove, or transfer and sees the wait message until 60 seconds, then the failure message | Meal create in flight | Admin sees MSG-11: Still working. Stay on this step. A save, mark, or read can take up to 60 seconds. A pay can take up to 5 minutes. until 60 seconds | Waiting is not a created meal |
| CAP-06 | repeat | REQ-11: admin opens orders and sees every order's status | Admin reopens orders | Same statuses as the meal booking record | Repeat read must match the count |
| CAP-06 | unauthorized | REQ-55: someone who is not admin tries to create or remove a meal; the action is refused and they see the unauthorized message | Subscriber creates a meal | Refused; MSG-10: You cannot do that on this order. Use the action for your role. | Only admin creates or removes meals |
| CAP-06 | partial | REQ-51: some booked, cancelled, or delivered counts are missing; admin sees which counts are missing | Some counts missing | Admin sees which counts are missing | Success measure needs the full count |

## contracts

| CTR | Provider | Consumer | Operation | Field meaning | Invariants | Errors |
|---|---|---|---|---|---|---|
| CTR-01 | Razorpay | healthy-foods | take payment for the repeating plan | payment details stay in the application; Razorpay manages payment at the gateway; accepted or failed | a failed pay leaves the plan unpaid; a second pay after success is refused; raw payment details are never shown | declined, unavailable |
| CTR-02 | healthy-foods-api | healthy-foods | record booked, ready, cancelled, delivered | one row per booked meal and its state; records are not deleted | booked versus delivered uses these rows; cancelled feeds the guardrail; admin sees metrics sliced from those records | missing row, unread count |

## nfr

Security: each actor signs in and acts only on the orders they fulfil; unauthorized attempts are refused (REQ-17: someone who is not the subscriber tries to change the plan; the change is refused and they see the unauthorized message, REQ-34: a subscriber signs up with email and signs in, then sees they are signed in and can start a plan, REQ-35: kitchen staff or the delivery person signs in after admin added them, then see they are signed in and can act on the meals they fulfil, REQ-46: sign-in fails; the actor is not signed in and sees the failed-sign-in message, REQ-55: someone who is not admin tries to create or remove a meal; the action is refused and they see the unauthorized message). Untrusted inputs follow PDC-26: diet, kitchen mark, and delivery mark reject empty or over-long; drop-off address and pin required; payment details never shown raw. Sign-in email is rejected when empty or missing @; a password is never shown; a failed sign-in shows the failed-sign-in message (PDC-37). Admin-created meal names must be greater than 5 and less than 32 characters (PDC-43, readiness Q21).
Reliability: a meal stays in one of STA-01: the subscriber has a meal on the plan for a slot through STA-04: the delivery person has handed the meal over; payment failure leaves the plan unpaid (REQ-07: payment fails or Razorpay is unavailable; the plan stays unpaid and the subscriber sees the payment-failed message). Records are not deleted (REQ-12: a meal is booked, cancelled, or delivered; the meal booking record holds those counts and records are not deleted).
Performance: waits show MSG-11: Still working. Stay on this step. A save, mark, or read can take up to 60 seconds. A pay can take up to 5 minutes. and become failure after 60 seconds, or after 5 minutes for payment (PDC-27: wait 60 seconds for save, mark, or read; 5 minutes for payment).
Observability: booked, cancelled, and delivered counts land in the meal booking record (CTR-02: healthy-foods-api records booked, ready, cancelled, and delivered; records are not deleted). Admin sees sliced metrics from those records (REQ-42: admin opens sliced metrics and sees sliced metrics; the underlying records remain).
Privacy: payment details, diet profile, drop-off, order status, payments and subscriptions tagged to users, and sign-in email are seen only by the parties named in exposures and data flows (PDC-23: payment details stay in the application; Razorpay manages gateway payment; admin tracks payments tagged to users, PDC-24: diet profile kept while the plan exists; seen by subscriber and kitchen; basis meal preparation, PDC-25: do not delete meal booking records; dashboard slices metrics for admin, PDC-32: keep drop-off address and pin on the booked meal; subscriber and delivery person see them, PDC-33: kitchen sees the diet profile for meal preparation, PDC-34: admin sees payments and subscriptions tagged to users, PDC-35: keep subscriptions tagged to users; admin sees them; records are not deleted, PDC-38: keep sign-in email on the account while the account exists; that actor and admin see it; basis sign-in). Admin-created meals stay while the meal exists (PDC-42); who sees them, how long, and on what basis.
Migration: N/A — no live product data to move.
Rollback: N/A — first release of this item; no prior repeating-meal plan to restore.
Operations: admin tracks every order's status, payments, and subscriptions tagged to users, and creates and removes meals (REQ-11: admin opens orders and sees every order's status, REQ-41: admin opens payments and subscriptions and sees payments and subscriptions tagged to users, REQ-52: admin creates a meal and sees the meal they created, REQ-53: admin removes a meal; admin sees the meal removed and sees the transfer-confirmation message).

Untrusted inputs (PDC-26: diet, kitchen mark, and delivery mark reject empty or over-long; drop-off address and pin required; payment details never shown raw): diet profile, kitchen mark, and delivery mark reject empty or over-long values; drop-off address and pin must be present before the delivery person sees them; payment details stay in the application and are never shown raw. Sign-in email is rejected when empty or missing @; a password is never shown; a failed sign-in shows the failed-sign-in message (PDC-37). Admin-created meal names must be greater than 5 and less than 32 characters (PDC-43, readiness Q21).

Data flows:
- Payment details stay in the application; Razorpay manages payment at the gateway; admin can track payments and subscriptions tagged to users; records are not deleted; basis: payment and admin audit (PDC-23: payment details stay in the application; Razorpay manages gateway payment; admin tracks payments tagged to users).
- Diet profile kept on the repeating plan while the plan exists; seen by subscriber and kitchen staff; basis: meal preparation (PDC-24: diet profile kept while the plan exists; seen by subscriber and kitchen; basis meal preparation).
- Booked, ready, cancelled, delivered counts kept on the meal booking record; records are not deleted; admin sees metrics sliced from those records; seen by kitchen staff, delivery person, and admin; basis: booked-versus-delivered count (PDC-25: do not delete meal booking records; dashboard slices metrics for admin).
- Drop-off address and location pin kept for the booked meal; seen by the subscriber and the delivery person; basis: delivery (PDC-32: keep drop-off address and pin on the booked meal; subscriber and delivery person see them).
- Subscriptions tagged to users kept; records are not deleted; seen by admin; basis: audit and support (PDC-35: keep subscriptions tagged to users; admin sees them; records are not deleted).
- Sign-in email kept on the account while the account exists; seen by that actor and admin; basis: sign-in (PDC-38: keep sign-in email on the account while the account exists; that actor and admin see it; basis sign-in).
- Admin-created meals stay while the meal exists; admin, the subscriber who books, and kitchen staff see them; basis meal fulfilment (PDC-42, readiness Q20).

## constraints

Budget: 8 weeks (PDC-06: appetite is 8 weeks). No by-when date.
Cancel timeline: admin configuration, default 24 hours (PDC-30: cancel timeline is admin configuration, default 24 hours).
Success window: 8 weeks from first release.
Wait: 60 seconds for a save, mark, or read; 5 minutes for payment (PDC-27: wait 60 seconds for save, mark, or read; 5 minutes for payment).

## non-goals

**Won't**
- Nutrition catalog and recommendations, because the job is receiving booked meals, not browsing foods (PDC-07: pause, skip, diet profiles, and payment gateway are in; nutrition catalog is out).

**Later**
- Social login and mobile-number sign-up. Email sign-up is this phase (PDC-18: bring in actor sign-in; email now; social and mobile later).

**Adjacent**
- None. `docs/prd/` holds no live PRD.

**Discovered**
- Actor sign-in — bring-in (PDC-18: bring in actor sign-in; email now; social and mobile later).
- Drop-off address and location pin — bring-in (PDC-19: bring in drop-off; subscriber sets address and pin; delivery sees the same).
- Meal identity for a booked slot — bring-in (PDC-20: bring in meal identity; kitchen sees the meal and the slot).
- Share the meal lifecycle to the subscriber — bring-in (PDC-31: share the meal lifecycle to the subscriber).
- Social login and mobile-number sign-up — later (PDC-18: bring in actor sign-in; email now; social and mobile later).
- Admin meal create and remove, and meal-plan transfer confirmation on removal — bring-in (PDC-39: bring in admin meal create and remove).

## assumptions

| ASM | Assumption | Evidence | Depends | Default if false | Confirm by | Status |
|---|---|---|---|---|---|---|
| ASM-01 | problem frequency, cost, and source are unknown | observed | REQ-12: a meal is booked, cancelled, or delivered; the meal booking record holds those counts and records are not deleted, success measure | Success still counts booked versus delivered; demand stays unmeasured | PM, readiness | confirmed |
| ASM-02 | the cancel timeline is currently 24 hours and the business can change it | declared | REQ-04: a subscriber cancels before the cancel timeline; the meal is cancelled and the subscriber sees it, REQ-05: a subscriber tries to cancel after the cancel timeline; the meal stays in its current state and the subscriber sees the cancel-after-timeline message, REQ-40: admin sets the cancel timeline; cancel uses the admin value, default 24 hours | Cancel uses whatever timeline admin sets | PM, readiness | confirmed |
| ASM-03 | 90% or fewer booked meals are delivered in the 8 weeks from first release | none | REQ-09: the delivery person hands over a ready meal; the meal is delivered and the delivery person sees it, REQ-10: a ready meal is not handed over by its slot; the meal is not delivered and the miss is visible on the meal booking record | The shape fails: booked meals stay booked or ready past their slot and are not delivered | PM, release | accepted-risk |
| ASM-04 | Kitchen and delivery roles were inferred from the ask, then confirmed by the PM | declared | REQ-08: kitchen staff mark a booked meal ready; the meal is ready and kitchen staff see ready, REQ-09: the delivery person hands over a ready meal; the meal is delivered and the delivery person sees it, REQ-33: kitchen staff mark a booked meal cancelled; the meal is cancelled and kitchen staff see cancelled | Kitchen and delivery cannot mark meals | PM, readiness | confirmed |

ASM-03: 90% or fewer booked meals are delivered in the 8 weeks from first release is the kill assumption (outline Q38), accepted as a release bet. The earlier 30% undelivered line was refuted at readiness Q4 and replaced on reshape.

## decisions

| PDC | Decision | Options | Chosen | Why | Source |
|---|---|---|---|---|---|
| PDC-01 | Job and problem evidence | A job rewrite; B paste evidence; C keep brief sentence | A | Brief names a delivery app and gives no counts | outline Q1 — Problem evidence |
| PDC-02 | Why now | A no trigger; B empty programme as trigger; C name a date | A | Brief names no date or event | outline Q2 — Why now |
| PDC-03 | Actors | A subscriber, preparer, delivery; B subscriber only; C PM names | A, later kitchen and admin | Repeating meals need receiver, preparer, deliverer; Q8 added kitchen and admin | outline Q3 — Actors |
| PDC-04 | Success count | A weekly subscribers; B use proposed; C PM pastes | Meals booked versus delivered, above 90% | PM named the count | outline Q4 — Success count |
| PDC-05 | Success window and guardrail | A 8 weeks, booking record, cancelled under 10%; B use proposed; C PM pastes | Window, landing, guardrail as answered | Remaining C7 fields | outline Q5 — Success window and guardrail |
| PDC-06 | Appetite | A 8 weeks; B 12 weeks; C PM names | 8 weeks | Matches the success window | outline Q6 — Appetite |
| PDC-07 | Scope | A first phase; B plus pause skip diets; C PM pastes | B plus payment gateway | PM brought pause, skip, diets, and payment in | outline Q7 — Scope |
| PDC-08 | Shape first ask | A subscriber place; B partner fulfilment; C no-build | Added delivery, kitchen, admin; no letter | PM named actors before picking a shape | outline Q8 — Shape |
| PDC-09 | Chosen shape | A subscriber-kitchen-delivery-admin; B partner; C no-build | A | Each named actor can act on a booked meal | outline Q9 — Shape with those actors |
| PDC-10 | Exposures | A kitchen, delivery, admin see named details; B admin does not; C only admin | A | Each named actor can do the Q9 action | outline Q10 — Exposures |
| PDC-11 | Data flows | A payment, diet, booking record; B no diet; C booking record only | A | Q7 put payment and diet profiles in this item | outline Q11 — Data flows |
| PDC-12 | States | A kitchen cancels; B subscriber can also cancel; C PM pastes | A, then Q13 added subscriber cancel | Kitchen marks ready or cancelled as named | outline Q12 — States |
| PDC-13 | Subscriber cancel state | A kitchen cancels; B subscriber can also cancel | Subscriber can cancel before the timeline | Q13 added the subscriber as a cancel mover | outline Q13 — Lifecycle |
| PDC-14 | Kill line | A 90% or fewer delivered; B use proposed; C PM pastes | Fail if undelivered above 30% | Superseded on reshape by outline Q38 | outline Q14 — Kill line |
| PDC-15 | Kill window and behaviour | A 8 weeks, undelivered past slot, evidence none; B use proposed; C PM pastes | A | Remaining C6 fields follow the 8-week window | outline Q15 — Kill window and behaviour |
| PDC-16 | Requirement count | Keep one REQ per distinct result; collapse to 3 per CAP | Keep distinct results | Pause, cancel-after-timeline, wait, and unauthorized are different observable results | write-prd draft |
| PDC-17 | Lifecycle stages | A all four in; B dependency-lost out; C change out | A all four in | Kitchen marks and pause or skip are already in | outline Q13 — Lifecycle |
| PDC-18 | Actor sign-in | Cut; later; bring-in | Bring in: email sign-up now; kitchen and delivery added by admin; first logged-in user is admin; social and mobile later | Each actor must act as themselves | readiness Q1 — Actor sign-in |
| PDC-19 | Drop-off | Cut; later; bring-in | Bring in: subscriber sets address and pin; delivery sees the same; maps navigation is the PM's named means to reach the drop-off | Delivery needs the drop-off Q10 already granted | readiness Q2 — Drop-off address |
| PDC-20 | Meal identity | Cut; later; bring-in | Bring in: kitchen sees the meal and the slot | Kitchen must confirm the correct meal | readiness Q3 — Meal identity |
| PDC-21 | Kill assumption | Confirmed; refuted | Recorded answer: refute. ASM-03 stays open on this candidate: a refuted kill does not go forward without a replacement | Owner answered refute; Q5 chose no replacement | readiness Q4 — Kill line on undelivered meals |
| PDC-22 | Replacement after the kill | A partner shape; B cut delivery; C no replacement | C — No replacement this round: keep the refuted kill, and reshape the outline | Owner chose C | readiness Q5 — Replacement after the kill |
| PDC-23 | Payment details | Pay-attempt only; while plan exists; 8-week window | Stay in the application; Razorpay manages gateway payment; admin tracks payments and subscriptions tagged to users | PM named hold, viewers, and Razorpay | readiness Q6 — Payment details retention |
| PDC-24 | Diet profile | While plan exists; current meal only; 8-week window with admin | While the plan exists; subscriber and kitchen; meal preparation | PM chose A | readiness Q7 — Diet profile retention |
| PDC-25 | Meal booking record | 8-week window; while plan exists; until delivered | Do not delete records; dashboard slices metrics for admin | Continuing business | readiness Q8 — Meal booking record retention |
| PDC-26 | Untrusted inputs | Shared length check; split handling; marks only | Diet, kitchen mark, delivery mark reject empty or over-long; drop-off address and pin required; payment details never shown raw | PM chose B | readiness Q9 — Untrusted input handling |
| PDC-27 | Wait bound | 30 s; 60 s; split | 60 seconds for save, mark, or read; 5 minutes for payment | PM answered B and 5 minutes for the gateway | readiness Q10 — Wait bound |
| PDC-28 | Message wording | All defaults; defaults plus MSG-11 wait bounds; rewrite two | Defaults, and MSG-11: Still working. Stay on this step. A save, mark, or read can take up to 60 seconds. A pay can take up to 5 minutes. | PM chose B | readiness Q11 — Message wording |
| PDC-29 | Problem evidence | Confirmed unknown; refuted known | Confirmed unknown | PM chose A | readiness Q12 — Problem evidence unknown |
| PDC-30 | Cancel timeline | Confirmed 24 hours; refuted; overridden | Admin configuration, default 24 hours | PM named admin config | readiness Q13 — Cancel timeline |
| PDC-31 | Subscriber lifecycle | Cut notices; later; bring in notices | Share the meal lifecycle to the subscriber | PM answered in those words | readiness Q14 — Subscriber notices |
| PDC-32 | Drop-off data flow | Keep address and pin; do not keep | Keep address and pin on the booked meal; subscriber and delivery person see them | Delivery needs the drop-off | readiness Q2 — Drop-off address |
| PDC-33 | Diet profile exposure | Kitchen sees diet profile; kitchen does not | Kitchen sees the diet profile | Kitchen prepares the meal | readiness Q7 — Diet profile retention |
| PDC-34 | Admin payments exposure | Admin sees payments and subscriptions tagged to users; admin does not | Admin sees payments and subscriptions tagged to users | PM named admin tracking for audit and support | readiness Q6 — Payment details retention |
| PDC-35 | Subscriptions data flow | Keep subscriptions tagged to users; do not keep | Keep subscriptions tagged to users; admin sees them; records are not deleted; basis audit and support | PM named admin tracking of subscriptions tagged to users, and records are not deleted | readiness Q6 — Payment details retention |
| PDC-36 | Who names the meal | Subscriber names; kitchen names; admin names | Admin presets meals: admin creates meals; new meals are added and existing ones can be removed; on removal the meal plan needs transfer confirmation to a new meal plan by admin | Owner answered in those words | readiness Q15 — Who names the meal |
| PDC-37 | Sign-in email and password | Default reject malformed email and never show a password; email only; password only | Reject empty email or email without @; never show a password; failed sign-in shows the failed-sign-in message | Acting PM set product handling after readiness R7a | readiness Q16 — Sign-in email and password |
| PDC-38 | Sign-in email retention | While the account exists, actor and admin; sign-in attempt only; actor, admin, kitchen, and delivery | Keep sign-in email on the account while the account exists; that actor and admin see it; basis sign-in | PM chose A | readiness Q17 — Sign-in email retention |
| PDC-39 | Admin meal create and remove | Cut; later; bring-in | Bring in: admin creates meals, can add new meals and remove existing ones; if a meal is removed, admin confirms transfer of the meal plan to a new meal plan | PM chose C | readiness Q18 — Admin meal create and remove |
| PDC-40 | Readiness loop at the cap | Accept; extend once; upstream; stop | Extend once: grant one more readiness round so candidate 1 can be revised, fold readiness Q15, Q16, Q17 and Q18, and name the admin meal surface | Owner chose B | readiness Q19 — Readiness loop at the cap |
| PDC-41 | Admin-created meal exposure | Subscriber and kitchen see the meal admin created; admin only | Subscriber sees the meal admin created when booking; kitchen sees that meal and the slot | Q15 named admin as who presets meals; Q3 already brought kitchen seeing the meal | readiness Q15 — Who names the meal |
| PDC-42 | Admin-created meal retention | Keep while meal exists; delete on remove | Keep while the meal exists; admin, the subscriber who books, and kitchen staff see them; basis meal fulfilment | Readiness Q20 answered A | readiness Q20 — Admin-created meal retention |
| PDC-43 | Admin-created meal name | Length check; store as entered | Name greater than 5 and less than 32 characters | Readiness Q21 | readiness Q21 — Admin-created meal name |
| PDC-44 | Replacement kill after reshape | Align kill with success; cut delivery; partner shape | Keep chosen shape; fail if 90% or fewer booked meals delivered in 8 weeks | Acting PM chose A after Q4 refute and Q5 reshape | outline Q38 — Replacement kill after reshape |

| PDC-45 | Outline Q16 | carried or reshape | each user signin in- subscriber can sign up- use email sign up for now- future-  | Carried from readiness or decided on reshape | outline Q16 |
| PDC-46 | Outline Q17 | carried or reshape | drop off using maps navigation- subscriber sets address and location pin- same i | Carried from readiness or decided on reshape | outline Q17 |
| PDC-47 | Outline Q18 | carried or reshape | kitchen staff should see the meal- so thy are able to check and confirm the corr | Carried from readiness or decided on reshape | outline Q18 |
| PDC-48 | Outline Q19 | carried or reshape | refute | Carried from readiness or decided on reshape | outline Q19 |
| PDC-49 | Outline Q20 | carried or reshape | C — No replacement this round: keep the refuted kill, and reshape the outline | Carried from readiness or decided on reshape | outline Q20 |
| PDC-50 | Outline Q21 | carried or reshape | payments details stay in application and management of payment at payment gatewa | Carried from readiness or decided on reshape | outline Q21 |
| PDC-51 | Outline Q22 | carried or reshape | A — Keep the diet profile while the plan exists; seen by the subscriber and kitc | Carried from readiness or decided on reshape | outline Q22 |
| PDC-52 | Outline Q23 | carried or reshape | don't delete any records- this is a continuing business- only dashboard can do t | Carried from readiness or decided on reshape | outline Q23 |
| PDC-53 | Outline Q24 | carried or reshape | B — Apply A to diet profile, kitchen mark, and delivery mark; drop-off address a | Carried from readiness or decided on reshape | outline Q24 |
| PDC-54 | Outline Q25 | carried or reshape | B- payment gateway- 5 mins | Carried from readiness or decided on reshape | outline Q25 |
| PDC-55 | Outline Q26 | carried or reshape | B — Use the defaults, and change message MSG-11 to name the wait: still working, | Carried from readiness or decided on reshape | outline Q26 |
| PDC-56 | Outline Q27 | carried or reshape | A — Confirmed: problem frequency, cost, and source are unknown; no count, cost,  | Carried from readiness or decided on reshape | outline Q27 |
| PDC-57 | Outline Q28 | carried or reshape | the expectation is that is a configuration set by admin- default - 24 hrs | Carried from readiness or decided on reshape | outline Q28 |
| PDC-58 | Outline Q29 | carried or reshape | share the meal lifecycle to the subscriber- | Carried from readiness or decided on reshape | outline Q29 |
| PDC-59 | Outline Q30 | carried or reshape | meals are pre set by admin- he creates the meals in the admin portal- new meals  | Carried from readiness or decided on reshape | outline Q30 |
| PDC-60 | Outline Q31 | carried or reshape | this is engineering decision and well teken in design phase- not a product call- | Carried from readiness or decided on reshape | outline Q31 |
| PDC-61 | Outline Q32 | carried or reshape | A — Keep sign-in email on the account while the account exists. That actor and a | Carried from readiness or decided on reshape | outline Q32 |
| PDC-62 | Outline Q33 | carried or reshape | C — Bring in: admin creates meals in the admin portal, can add new meals and rem | Carried from readiness or decided on reshape | outline Q33 |
| PDC-63 | Outline Q34 | carried or reshape | B — Extend once: grant one more readiness round so candidate 1 can be revised, f | Carried from readiness or decided on reshape | outline Q34 |
| PDC-64 | Outline Q35 | carried or reshape | A — Keep admin-created meals while the meal exists. Admin, the subscriber who bo | Carried from readiness or decided on reshape | outline Q35 |
| PDC-65 | Outline Q36 | carried or reshape | name should be less than 32 chars and greater than 5 | Carried from readiness or decided on reshape | outline Q36 |
| PDC-66 | Outline Q37 | carried or reshape | C — Upstream: reshape the outline. Readiness Q4 closed kill assumption ASM-03 re | Carried from readiness or decided on reshape | outline Q37 |

| PDC-67 | Delphi Q1 | keep or change | Keep assumption ASM-03 | Acting PM answered after round 1 | delphi Q1 |
| PDC-68 | Delphi Q2 | keep or change | Keep decision PDC-44 kill line | Acting PM answered after round 1 | delphi Q2 |
| PDC-69 | Delphi Q3 | keep or change | Keep decision PDC-04 success threshold | Acting PM answered after round 1 | delphi Q3 |
| PDC-70 | Delphi Q4 | keep or change | Keep decision PDC-05 guardrail | Acting PM answered after round 1 | delphi Q4 |
| PDC-71 | Delphi Q5 | keep or change | Count rules: cancelled meals stay in booked count; delivered includes late marks; future slots wait | Acting PM answered after round 1 | delphi Q5 |
| PDC-72 | Close ASM-03 | accepted-risk; refuted | accepted-risk until release | Acting PM accepts the bet; only real use settles it | delphi Q1 — Kill assumption ASM-03 |
| PDC-73 | Promote | candidate 1; candidate 2 | candidate 1 | Acting PM chose the only handed-over candidate | evaluate Q23 — Promote |
| PDC-74 | Owner scope | Keep full phase; move pause skip diet later | Keep this phase as scoped, including SCP-05 and SCP-06 | Owner answered A on packet Q1 | owner Q1 — Smaller phase for the owner packet |
| PDC-75 | Owner review Q8 | keep or change | Keep PDC-05 as the cancel guardrail | Owner answered A | owner Q8 |
| PDC-76 | Owner review Q10 | keep or change | Keep ASM-03 as accepted-risk until release | Owner answered A | owner Q10 |
PDC-09: chosen shape is subscriber plans and pays; kitchen marks ready or cancelled; delivery person delivers; admin tracks orders refines PDC-08: shapes considered; PM added delivery, kitchen, and admin. PDC-05: success window 8 weeks, count lands in the meal booking record, cancelled under 10% refines PDC-04: success counts meals booked versus delivered, above 90%. PDC-15: kill window 8 weeks; wrong behaviour is undelivered past the slot refines PDC-14: fail if undelivered booked meals are above 30%. PDC-13: subscriber can cancel before the cancel timeline refines PDC-12: booked, ready, cancelled, and delivered states and movers. PDC-22: no replacement this round; keep the refuted kill and reshape the outline refines PDC-09: chosen shape is subscriber plans and pays; kitchen marks ready or cancelled; delivery person delivers; admin tracks orders. PDC-39: bring in admin meal create and remove refines PDC-36: admin presets meals.

### challenge

| Check | Verdict | Q | Evidence |
|---|---|---|---|
| C1 | asked | Q9 | Job rewritten without the brief's app wording (Q1); shape chosen in Q9 |
| C2 | asked | Q2 | No trigger; harm low if nothing ships |
| C3 | asked | Q9 | Three shapes listed; PM chose the subscriber-kitchen-delivery-admin shape |
| C4 | asked | Q11 | Actors named in Q3; exposures Q10; data flows Q11 |
| C5 | settled | | No live PRD in docs/prd/ |
| C6 | asked | Q38 | Fail if 90% or fewer booked meals delivered in 8 weeks |
| C7 | asked | Q5 | More than 90% of booked meals delivered in 8 weeks |
| C8 | asked | Q12 | Booked, ready, cancelled, delivered; subscriber cancel added in Q13 |
| C9 | asked | Q13 | All four lifecycle stages in |
| C10 | asked | Q6 | Appetite 8 weeks |
| C11 | asked | Q1 | Evidence none; workaround cook, buy, or order one at a time |
| C12 | asked | Q7 | Scope B plus payment; later items brought in |

## seams

- Subscriber → healthy-foods → sign-in, plan, book a meal admin created, pay, pause, skip, diet profile, drop-off, cancel, meal lifecycle.
- Kitchen staff → healthy-foods → sign-in, meal and slot, ready or cancelled mark.
- Delivery person → healthy-foods → sign-in, ready meal, drop-off address and pin, delivered mark.
- Admin → healthy-foods → first-user admin, add kitchen and delivery users, create and remove meals, transfer confirmation, cancel timeline, orders, payments, sliced metrics.
- Razorpay → outside party → payment at the gateway.
- Meal booking record → healthy-foods-api → booked, ready, cancelled, delivered counts; records kept.

## open-questions

| OPQ | Question | Owner | Blocking | Required by | Default |
|---|---|---|---|---|---|

## states

Primary entity: booked meal (PDC-12: booked, ready, cancelled, and delivered states and movers, PDC-13: subscriber can cancel before the cancel timeline).

| STA | State | Meaning | Mover | Settled by |
|---|---|---|---|---|
| STA-01 | booked | the subscriber has a meal on the plan for a slot | subscriber | PDC-12: booked, ready, cancelled, and delivered states and movers |
| STA-02 | ready | kitchen has marked the meal ready | kitchen staff | PDC-12: booked, ready, cancelled, and delivered states and movers |
| STA-03 | cancelled | the meal will not be delivered | kitchen staff, or subscriber before the cancel timeline | PDC-13: subscriber can cancel before the cancel timeline |
| STA-04 | delivered | the delivery person has handed the meal over | delivery person | PDC-12: booked, ready, cancelled, and delivered states and movers |

Lifecycle of a booked meal (PDC-17: create, change, retire, and dependency-lost are all in): create in, change in, retire in, dependency-lost in.
The subscriber sees each of these states (PDC-31: share the meal lifecycle to the subscriber, REQ-39: a meal moves booked, ready, cancelled, or delivered, and the subscriber sees that lifecycle state).

## messages

| MSG | When | Words | REQ |
|---|---|---|---|
| MSG-05 | Cancel after the timeline | This meal can no longer be cancelled. You can pause or skip a later meal on the plan. | REQ-05: a subscriber tries to cancel after the cancel timeline; the meal stays in its current state and the subscriber sees the cancel-after-timeline message |
| MSG-06 | Payment failed or gateway unavailable | Payment did not go through. The plan is unpaid. You can try paying again. | REQ-07: payment fails or Razorpay is unavailable; the plan stays unpaid and the subscriber sees the payment-failed message |
| MSG-07 | Kitchen has no booked meal | There is no booked meal to mark. Check again when a subscriber books. | REQ-14: kitchen staff have no booked meal to mark and see the empty-kitchen message |
| MSG-08 | Delivery has no ready meal | There is no ready meal to deliver. Check again when kitchen marks a meal ready. | REQ-15: the delivery person has no ready meal and sees the empty-delivery message |
| MSG-09 | Admin has no orders | There are no orders yet. Check again after a subscriber books. | REQ-16: admin has no orders and sees the empty-orders message |
| MSG-10 | Unauthorized action | You cannot do that on this order. Use the action for your role. | REQ-17: someone who is not the subscriber tries to change the plan; the change is refused and they see the unauthorized message |
| MSG-11 | Wait in flight | Still working. Stay on this step. A save, mark, or read can take up to 60 seconds. A pay can take up to 5 minutes. | REQ-13: a subscriber waits on a plan, pause, skip, or diet save and sees the wait message until 60 seconds, then the failure message |
| MSG-12 | Wait bound passed or save failed | That did not finish. Try again. | REQ-18: a plan, pause, skip, or diet save fails or the plan cannot be saved; the subscriber sees the failure message and can retry |
| MSG-13 | Sign-in failed | Sign-in did not succeed. You are not signed in. You can try signing in again. | REQ-46: sign-in fails; the actor is not signed in and sees the failed-sign-in message |
| MSG-14 | Diet saved, pause not saved | Diet profile saved. Pause was not saved. You can pause again. | REQ-45: a diet profile save lands and a pause save does not; the subscriber sees the partial-save message |
| MSG-15 | Meal removed | This meal is removed. Confirm transfer of the meal plan to a new meal plan. | REQ-53: admin removes a meal; admin sees the meal removed and sees the transfer-confirmation message |
| MSG-16 | Admin has no meals | There are no meals yet. Create a meal before a subscriber books. | REQ-56: admin has no meals and sees the empty-meals message |


## grounding

Grounded PRD: the signed PRD plus its accepted CRs in supersession order. The signed PRD and the applied CRs are marked superseded by this file once it passes the prd gate.

| Input | Path | Commit |
|---|---|---|
| Base PRD | the signed PRD of INIT-HF-001 | ab2be77ab7728ad21b31afcf8144f0a44320ae79 |

### CRs applied, in order

| Order | CR | Approval commit | Approval review | Supersedes |
|---|---|---|---|---|
| 1 | INIT-HF-001/CR-01 | 86ab062f98da0cd6b544d3d10e2050a30e191fab | https://github.com/nirman-box/healthy-foods-meta/pull/11#pullrequestreview-6573175819 | — |
| 2 | INIT-HF-001/CR-02 | 86ab062f98da0cd6b544d3d10e2050a30e191fab | https://github.com/nirman-box/healthy-foods-meta/pull/11#pullrequestreview-6573175819 | — |
| 3 | INIT-HF-001/CR-03 | 5cc0687963f967559a1e6023e14957e91651694c | https://github.com/nirman-box/healthy-foods-meta/pull/11#pullrequestreview-6573191960 | — |

### Supersedes

Every document this grounded PRD supersedes, with its digest at the commit it was signed or accepted.

| Document | Path | Commit | Digest |
|---|---|---|---|
| base PRD | the signed PRD | ab2be77ab7728ad21b31afcf8144f0a44320ae79 | sha256:99f6486177267a43ce5ba2fa9da0a05232193e81575cf320a08904ae824ebc3b |
| INIT-HF-001/CR-01 | docs/prd/INIT-HF-001/cr/CR-01.md | 86ab062f98da0cd6b544d3d10e2050a30e191fab | sha256:a523c983d4c7b7ef1b23711365f38a2c6dec1cade3ab4458277e2bb1f6d33378 |
| INIT-HF-001/CR-02 | docs/prd/INIT-HF-001/cr/CR-02.md | 86ab062f98da0cd6b544d3d10e2050a30e191fab | sha256:032bef75d4afafb5e668d1c01cd65254005bccae4acdb6afd0f9206549b35e97 |
| INIT-HF-001/CR-03 | docs/prd/INIT-HF-001/cr/CR-03.md | 5cc0687963f967559a1e6023e14957e91651694c | sha256:47729ffb715d1129deb3bbbfb8912e83f9bfb72646ba9a4e831a422d1122a21a |

### CRs skipped

| CR | Why |
|---|---|
| — | none |

### Change trail

| ID | Changes, in order | Last changed by | State |
|---|---|---|---|
| INIT-HF-001 REQ-02 | INIT-HF-001/CR-01 replace | INIT-HF-001/CR-01 | live |
| INIT-HF-001 REQ-36 | INIT-HF-001/CR-02 replace | INIT-HF-001/CR-02 | live |
| INIT-HF-001 REQ-59 | INIT-HF-001/CR-03 add | INIT-HF-001/CR-03 | live |
## manifest

```json
{
  "id": "INIT-HF-001",
  "candidate": null,
  "supersedes": null,
  "read": [
    ".prayog/service-catalog-nirman-box.yaml",
    "brief",
    "docs/outline/INIT-HF-001.md",
    "docs/prd/INIT-HF-001.md",
    "docs/prd/INIT-HF-001/1.md",
    "docs/prd/INIT-HF-001/cr/CR-01.md",
    "docs/prd/INIT-HF-001/cr/CR-02.md",
    "docs/prd/INIT-HF-001/cr/CR-03.md",
    "docs/readiness/INIT-HF-001/questions.md",
    "docs/readiness/INIT-HF-001/report.md",
    "prayog-skills/references/assumptions.md",
    "prayog-skills/references/ids.md",
    "prayog-skills/references/manifest-core.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/references/objective.md",
    "prayog-skills/references/prompt-architecture.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/sources.md",
    "prayog-skills/skills/write-prd/SKILL.md",
    "prayog-skills/skills/write-prd/references/prd-schema.md"
  ],
  "outline_questions": [
    "Q1",
    "Q2",
    "Q3",
    "Q4",
    "Q5",
    "Q6",
    "Q7",
    "Q8",
    "Q9",
    "Q10",
    "Q11",
    "Q12",
    "Q13",
    "Q14",
    "Q15",
    "Q16",
    "Q17",
    "Q18",
    "Q19",
    "Q20",
    "Q21",
    "Q22",
    "Q23",
    "Q24",
    "Q25",
    "Q26",
    "Q27",
    "Q28",
    "Q29",
    "Q30",
    "Q31",
    "Q32",
    "Q33",
    "Q34",
    "Q35",
    "Q36",
    "Q37",
    "Q38"
  ],
  "ids": {
    "caps": [
      {
        "id": "CAP-01",
        "journeys": [
          "JRN-01",
          "JRN-02"
        ],
        "scope": [
          "SCP-01",
          "SCP-05",
          "SCP-06",
          "SCP-11"
        ]
      },
      {
        "id": "CAP-02",
        "journeys": [
          "JRN-01",
          "JRN-02"
        ],
        "scope": [
          "SCP-02",
          "SCP-10"
        ]
      },
      {
        "id": "CAP-03",
        "journeys": [
          "JRN-01"
        ],
        "scope": [
          "SCP-07"
        ]
      },
      {
        "id": "CAP-04",
        "journeys": [
          "JRN-03"
        ],
        "scope": [
          "SCP-08"
        ]
      },
      {
        "id": "CAP-05",
        "journeys": [
          "JRN-01",
          "JRN-04"
        ],
        "scope": [
          "SCP-03",
          "SCP-12"
        ]
      },
      {
        "id": "CAP-06",
        "journeys": [
          "JRN-05"
        ],
        "scope": [
          "SCP-04",
          "SCP-09",
          "SCP-13"
        ]
      }
    ],
    "reqs": [
      {
        "id": "REQ-01",
        "cap": "CAP-01",
        "evidence": "A run: start a plan and read it back",
        "journeys": [
          "JRN-01"
        ]
      },
      {
        "id": "REQ-02",
        "cap": "CAP-01",
        "evidence": "A run: pause a plan and read it back",
        "journeys": [
          "JRN-02"
        ]
      },
      {
        "id": "REQ-03",
        "cap": "CAP-02",
        "evidence": "A run: book a meal and read its state",
        "journeys": [
          "JRN-01"
        ]
      },
      {
        "id": "REQ-04",
        "cap": "CAP-02",
        "evidence": "A run: cancel inside the timeline",
        "journeys": [
          "JRN-02"
        ]
      },
      {
        "id": "REQ-05",
        "cap": "CAP-02",
        "evidence": "A run: cancel after the timeline",
        "journeys": [
          "JRN-02"
        ]
      },
      {
        "id": "REQ-06",
        "cap": "CAP-03",
        "evidence": "A run against Razorpay",
        "journeys": [
          "JRN-01"
        ]
      },
      {
        "id": "REQ-07",
        "cap": "CAP-03",
        "evidence": "A run with a failed payment",
        "journeys": [
          "JRN-01"
        ]
      },
      {
        "id": "REQ-08",
        "cap": "CAP-04",
        "evidence": "A run: mark ready",
        "journeys": [
          "JRN-03"
        ]
      },
      {
        "id": "REQ-09",
        "cap": "CAP-05",
        "evidence": "A run: mark delivered",
        "journeys": [
          "JRN-04"
        ]
      },
      {
        "id": "REQ-10",
        "cap": "CAP-05",
        "evidence": "A run: leave a ready meal past its slot",
        "journeys": [
          "JRN-04"
        ]
      },
      {
        "id": "REQ-11",
        "cap": "CAP-06",
        "evidence": "A run: admin reads order status",
        "journeys": [
          "JRN-05"
        ]
      },
      {
        "id": "REQ-12",
        "cap": "CAP-06",
        "evidence": "A measurement of the meal booking record",
        "journeys": [
          "JRN-05"
        ]
      },
      {
        "id": "REQ-13",
        "cap": "CAP-01",
        "evidence": "A run that holds the save past 60 seconds",
        "journeys": [
          "JRN-01",
          "JRN-02"
        ]
      },
      {
        "id": "REQ-14",
        "cap": "CAP-04",
        "evidence": "A run with no booked meals",
        "journeys": [
          "JRN-03"
        ]
      },
      {
        "id": "REQ-15",
        "cap": "CAP-05",
        "evidence": "A run with no ready meals",
        "journeys": [
          "JRN-04"
        ]
      },
      {
        "id": "REQ-16",
        "cap": "CAP-06",
        "evidence": "A run with no orders",
        "journeys": [
          "JRN-05"
        ]
      },
      {
        "id": "REQ-17",
        "cap": "CAP-01",
        "evidence": "A run as another actor",
        "journeys": [
          "JRN-01",
          "JRN-02"
        ]
      },
      {
        "id": "REQ-18",
        "cap": "CAP-01",
        "evidence": "A run with a failed plan save",
        "journeys": [
          "JRN-01",
          "JRN-02"
        ]
      },
      {
        "id": "REQ-19",
        "cap": "CAP-02",
        "evidence": "A run with a failed book",
        "journeys": [
          "JRN-01",
          "JRN-02"
        ]
      },
      {
        "id": "REQ-20",
        "cap": "CAP-02",
        "evidence": "A run that holds the book past 60 seconds",
        "journeys": [
          "JRN-01",
          "JRN-02"
        ]
      },
      {
        "id": "REQ-21",
        "cap": "CAP-03",
        "evidence": "A run that holds payment past 5 minutes",
        "journeys": [
          "JRN-01"
        ]
      },
      {
        "id": "REQ-22",
        "cap": "CAP-04",
        "evidence": "A run with a failed kitchen mark",
        "journeys": [
          "JRN-03"
        ]
      },
      {
        "id": "REQ-23",
        "cap": "CAP-04",
        "evidence": "A run that holds the mark past 60 seconds",
        "journeys": [
          "JRN-03"
        ]
      },
      {
        "id": "REQ-24",
        "cap": "CAP-05",
        "evidence": "A run with a failed delivered mark",
        "journeys": [
          "JRN-04"
        ]
      },
      {
        "id": "REQ-25",
        "cap": "CAP-05",
        "evidence": "A run that holds the mark past 60 seconds",
        "journeys": [
          "JRN-04"
        ]
      },
      {
        "id": "REQ-26",
        "cap": "CAP-06",
        "evidence": "A run with a failed admin read",
        "journeys": [
          "JRN-05"
        ]
      },
      {
        "id": "REQ-27",
        "cap": "CAP-06",
        "evidence": "A run that holds the read past 60 seconds",
        "journeys": [
          "JRN-05"
        ]
      },
      {
        "id": "REQ-28",
        "cap": "CAP-02",
        "evidence": "A run as another actor on a booked meal",
        "journeys": [
          "JRN-02"
        ]
      },
      {
        "id": "REQ-29",
        "cap": "CAP-03",
        "evidence": "A run as another actor paying",
        "journeys": [
          "JRN-01"
        ]
      },
      {
        "id": "REQ-30",
        "cap": "CAP-04",
        "evidence": "A run as a non-kitchen actor marking",
        "journeys": [
          "JRN-03"
        ]
      },
      {
        "id": "REQ-31",
        "cap": "CAP-05",
        "evidence": "A run as a non-delivery actor marking delivered",
        "journeys": [
          "JRN-04"
        ]
      },
      {
        "id": "REQ-32",
        "cap": "CAP-06",
        "evidence": "A run as a non-admin actor opening every order",
        "journeys": [
          "JRN-05"
        ]
      },
      {
        "id": "REQ-33",
        "cap": "CAP-04",
        "evidence": "A run: mark cancelled",
        "journeys": [
          "JRN-03"
        ]
      },
      {
        "id": "REQ-34",
        "cap": "CAP-01",
        "evidence": "A run: email sign-up and sign-in",
        "journeys": [
          "JRN-01"
        ]
      },
      {
        "id": "REQ-35",
        "cap": "CAP-04",
        "evidence": "A run: admin adds the user, then that user signs in",
        "journeys": [
          "JRN-03",
          "JRN-04"
        ]
      },
      {
        "id": "REQ-36",
        "cap": "CAP-06",
        "evidence": "A run: first sign-up becomes admin",
        "journeys": [
          "JRN-05"
        ]
      },
      {
        "id": "REQ-37",
        "cap": "CAP-05",
        "evidence": "A run: set drop-off and read it as delivery",
        "journeys": [
          "JRN-01",
          "JRN-04"
        ]
      },
      {
        "id": "REQ-38",
        "cap": "CAP-04",
        "evidence": "A run: kitchen reads meal and slot",
        "journeys": [
          "JRN-03"
        ]
      },
      {
        "id": "REQ-39",
        "cap": "CAP-02",
        "evidence": "A run: subscriber reads meal state after each move",
        "journeys": [
          "JRN-02"
        ]
      },
      {
        "id": "REQ-40",
        "cap": "CAP-06",
        "evidence": "A run: change the timeline and cancel against it",
        "journeys": [
          "JRN-05"
        ]
      },
      {
        "id": "REQ-41",
        "cap": "CAP-06",
        "evidence": "A run: admin reads a payment tagged to a user",
        "journeys": [
          "JRN-05"
        ]
      },
      {
        "id": "REQ-42",
        "cap": "CAP-06",
        "evidence": "A run: slice metrics and read a kept record",
        "journeys": [
          "JRN-05"
        ]
      },
      {
        "id": "REQ-43",
        "cap": "CAP-01",
        "evidence": "A run: skip a week and read it back",
        "journeys": [
          "JRN-02"
        ]
      },
      {
        "id": "REQ-44",
        "cap": "CAP-01",
        "evidence": "A run: save a diet profile and read it back",
        "journeys": [
          "JRN-01"
        ]
      },
      {
        "id": "REQ-45",
        "cap": "CAP-01",
        "evidence": "A run: save diet, fail pause",
        "journeys": [
          "JRN-01",
          "JRN-02"
        ]
      },
      {
        "id": "REQ-46",
        "cap": "CAP-01",
        "evidence": "A run with a failed sign-in",
        "journeys": [
          "JRN-01"
        ]
      },
      {
        "id": "REQ-47",
        "cap": "CAP-02",
        "evidence": "A run: cancel and hold the count update",
        "journeys": [
          "JRN-02"
        ]
      },
      {
        "id": "REQ-48",
        "cap": "CAP-03",
        "evidence": "A run: gateway success, plan unpaid",
        "journeys": [
          "JRN-01"
        ]
      },
      {
        "id": "REQ-49",
        "cap": "CAP-04",
        "evidence": "A run: mark ready and hold the delivery list",
        "journeys": [
          "JRN-03"
        ]
      },
      {
        "id": "REQ-50",
        "cap": "CAP-05",
        "evidence": "A run: hand over without recording delivered",
        "journeys": [
          "JRN-04"
        ]
      },
      {
        "id": "REQ-51",
        "cap": "CAP-06",
        "evidence": "A run with a partial count",
        "journeys": [
          "JRN-05"
        ]
      },
      {
        "id": "REQ-52",
        "cap": "CAP-06",
        "evidence": "A run: admin creates a meal and reads it back",
        "journeys": [
          "JRN-05"
        ]
      },
      {
        "id": "REQ-53",
        "cap": "CAP-06",
        "evidence": "A run: admin removes a meal",
        "journeys": [
          "JRN-05"
        ]
      },
      {
        "id": "REQ-54",
        "cap": "CAP-06",
        "evidence": "A run: confirm meal-plan transfer",
        "journeys": [
          "JRN-05"
        ]
      },
      {
        "id": "REQ-55",
        "cap": "CAP-06",
        "evidence": "A run as a non-admin actor creating a meal",
        "journeys": [
          "JRN-05"
        ]
      },
      {
        "id": "REQ-56",
        "cap": "CAP-06",
        "evidence": "A run with no meals",
        "journeys": [
          "JRN-05"
        ]
      },
      {
        "id": "REQ-57",
        "cap": "CAP-06",
        "evidence": "A run with a failed meal create",
        "journeys": [
          "JRN-05"
        ]
      },
      {
        "id": "REQ-58",
        "cap": "CAP-06",
        "evidence": "A run that holds the meal create past 60 seconds",
        "journeys": [
          "JRN-05"
        ]
      },
      {
        "id": "REQ-59",
        "cap": "CAP-01",
        "evidence": "A run: open each of those screens and read the visual system"
      }
    ],
    "journeys": [
      "JRN-01",
      "JRN-02",
      "JRN-03",
      "JRN-04",
      "JRN-05"
    ],
    "contracts": [
      {
        "id": "CTR-01",
        "provider": "Razorpay",
        "consumer": "healthy-foods"
      },
      {
        "id": "CTR-02",
        "provider": "healthy-foods-api",
        "consumer": "healthy-foods"
      }
    ],
    "open_questions": [],
    "states": [
      {
        "id": "STA-01",
        "name": "booked",
        "meaning": "the subscriber has a meal on the plan for a slot",
        "mover": "subscriber",
        "decision": "PDC-12"
      },
      {
        "id": "STA-02",
        "name": "ready",
        "meaning": "kitchen has marked the meal ready",
        "mover": "kitchen staff",
        "decision": "PDC-12"
      },
      {
        "id": "STA-03",
        "name": "cancelled",
        "meaning": "the meal will not be delivered",
        "mover": "kitchen staff, or subscriber before the cancel timeline",
        "decision": "PDC-13"
      },
      {
        "id": "STA-04",
        "name": "delivered",
        "meaning": "the delivery person has handed the meal over",
        "mover": "delivery person",
        "decision": "PDC-12"
      }
    ],
    "messages": [
      {
        "id": "MSG-05",
        "req": "REQ-05",
        "text": "This meal can no longer be cancelled. You can pause or skip a later meal on the plan."
      },
      {
        "id": "MSG-06",
        "req": "REQ-07",
        "text": "Payment did not go through. The plan is unpaid. You can try paying again."
      },
      {
        "id": "MSG-07",
        "req": "REQ-14",
        "text": "There is no booked meal to mark. Check again when a subscriber books."
      },
      {
        "id": "MSG-08",
        "req": "REQ-15",
        "text": "There is no ready meal to deliver. Check again when kitchen marks a meal ready."
      },
      {
        "id": "MSG-09",
        "req": "REQ-16",
        "text": "There are no orders yet. Check again after a subscriber books."
      },
      {
        "id": "MSG-10",
        "req": "REQ-17",
        "text": "You cannot do that on this order. Use the action for your role."
      },
      {
        "id": "MSG-11",
        "req": "REQ-13",
        "text": "Still working. Stay on this step. A save, mark, or read can take up to 60 seconds. A pay can take up to 5 minutes."
      },
      {
        "id": "MSG-12",
        "req": "REQ-18",
        "text": "That did not finish. Try again."
      },
      {
        "id": "MSG-13",
        "req": "REQ-46",
        "text": "Sign-in did not succeed. You are not signed in. You can try signing in again."
      },
      {
        "id": "MSG-14",
        "req": "REQ-45",
        "text": "Diet profile saved. Pause was not saved. You can pause again."
      },
      {
        "id": "MSG-15",
        "req": "REQ-53",
        "text": "This meal is removed. Confirm transfer of the meal plan to a new meal plan."
      },
      {
        "id": "MSG-16",
        "req": "REQ-56",
        "text": "There are no meals yet. Create a meal before a subscriber books."
      }
    ]
  },
  "problem": {
    "frequency": "unknown",
    "cost": "unknown",
    "source": "not given",
    "evidence": "none",
    "workaround": "people cook, buy, or order meals one at a time"
  },
  "budget": {
    "weeks": 8,
    "decision": "PDC-06"
  },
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
  "scope": {
    "phase": 1,
    "in": [
      {
        "id": "SCP-01",
        "what": "start a repeating healthy-meal plan"
      },
      {
        "id": "SCP-02",
        "what": "book meals against that plan"
      },
      {
        "id": "SCP-03",
        "what": "deliver a booked meal"
      },
      {
        "id": "SCP-04",
        "what": "count meals booked versus delivered"
      },
      {
        "id": "SCP-05",
        "what": "pause or skip a week"
      },
      {
        "id": "SCP-06",
        "what": "custom diet profiles"
      },
      {
        "id": "SCP-07",
        "what": "pay through a payment gateway"
      },
      {
        "id": "SCP-08",
        "what": "kitchen marks a meal ready or cancelled"
      },
      {
        "id": "SCP-09",
        "what": "admin tracks orders"
      },
      {
        "id": "SCP-10",
        "what": "subscriber cancels before the cancel timeline"
      },
      {
        "id": "SCP-11",
        "what": "actor sign-in with email"
      },
      {
        "id": "SCP-12",
        "what": "subscriber sets drop-off address and location pin"
      },
      {
        "id": "SCP-13",
        "what": "admin creates and removes meals, with transfer confirmation"
      }
    ],
    "wont": [
      {
        "what": "nutrition catalog and recommendations",
        "why": "the job is receiving booked meals, not browsing foods"
      }
    ],
    "later": [],
    "discovered": [
      {
        "what": "actor sign-in",
        "choice": "bring-in",
        "decision": "PDC-18"
      },
      {
        "what": "drop-off address capture",
        "choice": "bring-in",
        "decision": "PDC-19"
      },
      {
        "what": "meal identity for a booked slot",
        "choice": "bring-in",
        "decision": "PDC-20"
      },
      {
        "what": "subscriber notice of ready, cancelled, or delivered",
        "choice": "bring-in",
        "decision": "PDC-31"
      },
      {
        "what": "social login and mobile-number sign-up",
        "choice": "later",
        "decision": "PDC-18"
      },
      {
        "what": "admin meal create and remove",
        "choice": "bring-in",
        "decision": "PDC-39"
      }
    ]
  },
  "lifecycle": {
    "entity": "booked meal",
    "stages": {
      "create": {
        "scope": "in",
        "decision": "PDC-17"
      },
      "change": {
        "scope": "in",
        "decision": "PDC-17"
      },
      "retire": {
        "scope": "in",
        "decision": "PDC-17"
      },
      "dependency-lost": {
        "scope": "in",
        "decision": "PDC-17"
      }
    }
  },
  "negative_paths": {
    "CAP-01": {
      "error": "REQ-18",
      "empty": "REQ-01",
      "unavailable": "REQ-18",
      "waiting": {
        "req": "REQ-13",
        "bound": "60 s"
      },
      "repeat": "REQ-02",
      "unauthorized": "REQ-17",
      "partial": "REQ-45"
    },
    "CAP-02": {
      "error": "REQ-19",
      "empty": "REQ-03",
      "unavailable": "REQ-19",
      "waiting": {
        "req": "REQ-20",
        "bound": "60 s"
      },
      "repeat": "REQ-04",
      "unauthorized": "REQ-28",
      "partial": "REQ-47"
    },
    "CAP-03": {
      "error": "REQ-07",
      "empty": "REQ-06",
      "unavailable": "REQ-07",
      "waiting": {
        "req": "REQ-21",
        "bound": "5 min"
      },
      "repeat": "REQ-06",
      "unauthorized": "REQ-29",
      "partial": "REQ-48"
    },
    "CAP-04": {
      "error": "REQ-22",
      "empty": "REQ-14",
      "unavailable": "REQ-22",
      "waiting": {
        "req": "REQ-23",
        "bound": "60 s"
      },
      "repeat": "REQ-08",
      "unauthorized": "REQ-30",
      "partial": "REQ-49"
    },
    "CAP-05": {
      "error": "REQ-24",
      "empty": "REQ-15",
      "unavailable": "REQ-24",
      "waiting": {
        "req": "REQ-25",
        "bound": "60 s"
      },
      "repeat": "REQ-09",
      "unauthorized": "REQ-31",
      "partial": "REQ-50"
    },
    "CAP-06": {
      "error": "REQ-57",
      "empty": "REQ-56",
      "unavailable": "REQ-26",
      "waiting": {
        "req": "REQ-58",
        "bound": "60 s"
      },
      "repeat": "REQ-11",
      "unauthorized": "REQ-55",
      "partial": "REQ-51"
    }
  },
  "success": {
    "counted_by": "actor",
    "counted": "meals booked versus meals delivered",
    "threshold": "more than 90% delivered",
    "window": "8 weeks from first release",
    "lands_in": "CTR-02",
    "guardrail": {
      "counted": "cancelled booked meals",
      "threshold": "under 10% of booked meals",
      "window": "8 weeks from first release"
    }
  },
  "data_flows": [
    {
      "data": "payment details",
      "from": "subscriber",
      "to": "the application",
      "who_can_see": "subscriber and admin",
      "retention": "not deleted",
      "basis": "payment and admin audit",
      "decision": "PDC-23"
    },
    {
      "data": "diet profile",
      "from": "subscriber",
      "to": "the repeating plan",
      "who_can_see": "subscriber and kitchen staff",
      "retention": "while the plan exists",
      "basis": "meal preparation",
      "decision": "PDC-24"
    },
    {
      "data": "booked ready cancelled delivered counts",
      "from": "kitchen staff, delivery person, and admin",
      "to": "meal booking record",
      "who_can_see": "kitchen staff, delivery person, and admin",
      "retention": "not deleted",
      "basis": "booked-versus-delivered count",
      "decision": "PDC-25"
    },
    {
      "data": "drop-off address and location pin",
      "from": "subscriber",
      "to": "the booked meal",
      "who_can_see": "subscriber and delivery person",
      "retention": "not deleted",
      "basis": "delivery",
      "decision": "PDC-32"
    },
    {
      "data": "subscriptions tagged to users",
      "from": "subscriber",
      "to": "the application",
      "who_can_see": "admin",
      "retention": "not deleted",
      "basis": "audit and support",
      "decision": "PDC-35"
    },
    {
      "data": "sign-in email",
      "from": "subscriber, kitchen staff, delivery person, and admin",
      "to": "the account",
      "who_can_see": "that actor and admin",
      "retention": "while the account exists",
      "basis": "sign-in",
      "decision": "PDC-38"
    },
    {
      "data": "admin-created meals",
      "from": "admin",
      "to": "the meal list",
      "who_can_see": "admin, the subscriber who books, and kitchen staff",
      "retention": "while the meal exists",
      "basis": "meal fulfilment",
      "decision": "PDC-42"
    }
  ],
  "untrusted_input": [
    {
      "input": "diet profile",
      "used_where": "stored on the repeating plan and rendered to kitchen staff",
      "handling": "reject empty or over-long values",
      "decision": "PDC-26"
    },
    {
      "input": "payment details",
      "used_where": "kept in the application and forwarded to Razorpay",
      "handling": "never shown raw",
      "decision": "PDC-26"
    },
    {
      "input": "drop-off",
      "used_where": "rendered to the delivery person",
      "handling": "address and pin must be present before the delivery person sees them",
      "decision": "PDC-26"
    },
    {
      "input": "kitchen ready or cancelled mark",
      "used_where": "stored on the booked meal",
      "handling": "reject empty or over-long values",
      "decision": "PDC-26"
    },
    {
      "input": "delivery delivered mark",
      "used_where": "stored on the booked meal",
      "handling": "reject empty or over-long values",
      "decision": "PDC-26"
    },
    {
      "input": "sign-in email",
      "used_where": "stored on the account and used to sign in",
      "handling": "reject an empty value or a value with no @",
      "decision": "PDC-37"
    },
    {
      "input": "sign-in password",
      "used_where": "used to sign in",
      "handling": "never show the password; a failed sign-in shows the failed-sign-in message",
      "decision": "PDC-37"
    },
    {
      "input": "admin-created meal name",
      "used_where": "stored on the meal list and rendered to subscriber and kitchen staff",
      "handling": "reject a name of 5 or fewer characters or 32 or more characters",
      "decision": "PDC-43"
    }
  ],
  "nfr": {
    "areas": {
      "security": "specified",
      "reliability": "specified",
      "performance": "specified",
      "observability": "specified",
      "privacy": "specified",
      "migration": "n/a",
      "rollback": "n/a",
      "operations": "specified"
    }
  },
  "adjacent": [],
  "exposures": [
    {
      "what": "booked meal and cancel or ready mark",
      "who": "kitchen staff",
      "audience": "internal",
      "basis": "meal fulfilment",
      "decision": "PDC-10"
    },
    {
      "what": "ready meal and drop-off",
      "who": "delivery person",
      "audience": "internal",
      "basis": "delivery",
      "decision": "PDC-10"
    },
    {
      "what": "every order's status",
      "who": "admin",
      "audience": "internal",
      "basis": "order tracking",
      "decision": "PDC-10"
    },
    {
      "what": "diet profile",
      "who": "kitchen staff",
      "audience": "internal",
      "basis": "meal preparation",
      "decision": "PDC-33"
    },
    {
      "what": "payments and subscriptions tagged to users",
      "who": "admin",
      "audience": "internal",
      "basis": "audit and support",
      "decision": "PDC-34"
    },
    {
      "what": "meal admin created",
      "who": "subscriber and kitchen staff",
      "audience": "internal",
      "basis": "meal fulfilment",
      "decision": "PDC-41"
    }
  ],
  "assumptions": [
    {
      "id": "ASM-01",
      "assumption": "problem frequency, cost, and source are unknown",
      "evidence": "observed",
      "kills_shape": false,
      "kind": "fact",
      "confirm_by": {
        "who": "product-manager",
        "stage": "readiness"
      },
      "status": "confirmed",
      "status_note": "product-manager confirmed from docs/outline/INIT-HF-001.md Q1 and docs/intake/INIT-HF-001.md",
      "from_outline": "problem frequency, cost, and source are unknown",
      "if_false": "success still counts booked versus delivered; demand stays unmeasured"
    },
    {
      "id": "ASM-02",
      "assumption": "the cancel timeline is currently 24 hours and the business can change it",
      "evidence": "declared",
      "declared_by": "product-manager",
      "kills_shape": false,
      "kind": "fact",
      "confirm_by": {
        "who": "product-manager",
        "stage": "readiness"
      },
      "status": "confirmed",
      "status_note": "product-manager stated the cancel timeline is admin configuration, default 24 hours, readiness Q13",
      "from_outline": "the cancel timeline is currently 24 hours and the business can change it",
      "if_false": "cancel uses whatever timeline admin sets"
    },
    {
      "id": "ASM-03",
      "assumption": "90% or fewer booked meals are delivered in the 8 weeks from first release",
      "evidence": "none",
      "kills_shape": true,
      "kind": "bet",
      "confirm_by": {
        "who": "product-manager",
        "stage": "release"
      },
      "status": "accepted-risk",
      "shown_false_by": "90% or fewer booked meals are delivered in the 8 weeks from first release",
      "if_false": "booked meals stay booked or ready past their slot and are not delivered",
      "status_note": "acting product-manager accepts this bet until release; shown false by the meal booking record"
    },
    {
      "id": "ASM-04",
      "assumption": "Kitchen and delivery roles were inferred from the ask, then confirmed by the PM",
      "evidence": "declared",
      "declared_by": "product-manager",
      "kills_shape": false,
      "kind": "fact",
      "confirm_by": {
        "who": "product-manager",
        "stage": "readiness"
      },
      "status": "confirmed",
      "status_note": "product-manager confirmed kitchen and delivery roles in outline Q3 and Q8",
      "from_outline": "Kitchen and delivery roles were inferred from the ask, then confirmed by the PM",
      "if_false": "kitchen and delivery cannot mark meals"
    }
  ],
  "decisions": [
    {
      "id": "PDC-01",
      "kind": "problem-evidence",
      "source_stage": "outline",
      "q": "Q1"
    },
    {
      "id": "PDC-02",
      "kind": "problem-evidence",
      "source_stage": "outline",
      "q": "Q2"
    },
    {
      "id": "PDC-03",
      "kind": "exposure",
      "source_stage": "outline",
      "q": "Q3"
    },
    {
      "id": "PDC-04",
      "kind": "success",
      "source_stage": "outline",
      "q": "Q4"
    },
    {
      "id": "PDC-05",
      "kind": "success",
      "source_stage": "outline",
      "q": "Q5",
      "refines": "PDC-04"
    },
    {
      "id": "PDC-06",
      "kind": "budget",
      "source_stage": "outline",
      "q": "Q6"
    },
    {
      "id": "PDC-07",
      "kind": "scope-change",
      "source_stage": "outline",
      "q": "Q7"
    },
    {
      "id": "PDC-08",
      "kind": "shape",
      "source_stage": "outline",
      "q": "Q8"
    },
    {
      "id": "PDC-09",
      "kind": "shape",
      "source_stage": "outline",
      "q": "Q9",
      "refines": "PDC-08"
    },
    {
      "id": "PDC-10",
      "kind": "exposure",
      "source_stage": "outline",
      "q": "Q10"
    },
    {
      "id": "PDC-11",
      "kind": "data-flow",
      "source_stage": "outline",
      "q": "Q11"
    },
    {
      "id": "PDC-12",
      "kind": "domain-state",
      "source_stage": "outline",
      "q": "Q12"
    },
    {
      "id": "PDC-13",
      "kind": "domain-state",
      "source_stage": "outline",
      "q": "Q13",
      "refines": "PDC-12"
    },
    {
      "id": "PDC-14",
      "kind": "success",
      "source_stage": "outline",
      "q": "Q14"
    },
    {
      "id": "PDC-15",
      "kind": "success",
      "source_stage": "outline",
      "q": "Q15",
      "refines": "PDC-14"
    },
    {
      "id": "PDC-16",
      "kind": "user-visible",
      "source_stage": "write-prd"
    },
    {
      "id": "PDC-17",
      "kind": "scope",
      "source_stage": "outline",
      "q": "Q13"
    },
    {
      "id": "PDC-18",
      "kind": "scope-change",
      "source_stage": "readiness",
      "q": "Q1",
      "knock_on": [
        "REQ-34",
        "REQ-35",
        "REQ-36",
        "REQ-46",
        "MSG-13",
        "JRN-01",
        "JRN-03",
        "JRN-04",
        "JRN-05"
      ]
    },
    {
      "id": "PDC-19",
      "kind": "scope-change",
      "source_stage": "readiness",
      "q": "Q2",
      "knock_on": [
        "REQ-37",
        "JRN-01",
        "JRN-04"
      ]
    },
    {
      "id": "PDC-20",
      "kind": "scope-change",
      "source_stage": "readiness",
      "q": "Q3",
      "knock_on": [
        "REQ-03",
        "REQ-38",
        "JRN-01",
        "JRN-03"
      ]
    },
    {
      "id": "PDC-21",
      "kind": "assumption",
      "source_stage": "readiness",
      "q": "Q4"
    },
    {
      "id": "PDC-22",
      "kind": "shape",
      "source_stage": "readiness",
      "q": "Q5",
      "refines": "PDC-09"
    },
    {
      "id": "PDC-23",
      "kind": "data-flow",
      "source_stage": "readiness",
      "q": "Q6",
      "knock_on": [
        "CTR-01",
        "REQ-06",
        "REQ-41"
      ]
    },
    {
      "id": "PDC-24",
      "kind": "data-flow",
      "source_stage": "readiness",
      "q": "Q7"
    },
    {
      "id": "PDC-25",
      "kind": "data-flow",
      "source_stage": "readiness",
      "q": "Q8",
      "knock_on": [
        "CTR-02",
        "REQ-12",
        "REQ-42"
      ]
    },
    {
      "id": "PDC-26",
      "kind": "user-visible",
      "source_stage": "readiness",
      "q": "Q9"
    },
    {
      "id": "PDC-27",
      "kind": "user-visible",
      "source_stage": "readiness",
      "q": "Q10",
      "knock_on": [
        "REQ-13",
        "REQ-20",
        "REQ-21",
        "REQ-23",
        "REQ-25",
        "REQ-27",
        "MSG-11"
      ]
    },
    {
      "id": "PDC-28",
      "kind": "user-visible",
      "source_stage": "readiness",
      "q": "Q11",
      "knock_on": [
        "MSG-05",
        "MSG-06",
        "MSG-07",
        "MSG-08",
        "MSG-09",
        "MSG-10",
        "MSG-11",
        "MSG-12"
      ]
    },
    {
      "id": "PDC-29",
      "kind": "assumption",
      "source_stage": "readiness",
      "q": "Q12"
    },
    {
      "id": "PDC-30",
      "kind": "assumption",
      "source_stage": "readiness",
      "q": "Q13",
      "knock_on": [
        "REQ-40"
      ]
    },
    {
      "id": "PDC-31",
      "kind": "scope-change",
      "source_stage": "readiness",
      "q": "Q14",
      "knock_on": [
        "REQ-39",
        "JRN-02"
      ]
    },
    {
      "id": "PDC-32",
      "kind": "data-flow",
      "source_stage": "readiness",
      "q": "Q2",
      "knock_on": [
        "REQ-37",
        "JRN-01",
        "JRN-04"
      ]
    },
    {
      "id": "PDC-33",
      "kind": "exposure",
      "source_stage": "readiness",
      "q": "Q7"
    },
    {
      "id": "PDC-34",
      "kind": "exposure",
      "source_stage": "readiness",
      "q": "Q6",
      "knock_on": [
        "REQ-41"
      ]
    },
    {
      "id": "PDC-35",
      "kind": "data-flow",
      "source_stage": "readiness",
      "q": "Q6",
      "knock_on": [
        "REQ-41"
      ]
    },
    {
      "id": "PDC-36",
      "kind": "user-visible",
      "source_stage": "readiness",
      "q": "Q15",
      "knock_on": [
        "REQ-03",
        "REQ-38",
        "JRN-01",
        "JRN-03"
      ]
    },
    {
      "id": "PDC-37",
      "kind": "user-visible",
      "source_stage": "readiness",
      "q": "Q16"
    },
    {
      "id": "PDC-38",
      "kind": "data-flow",
      "source_stage": "readiness",
      "q": "Q17"
    },
    {
      "id": "PDC-39",
      "kind": "scope-change",
      "source_stage": "readiness",
      "q": "Q18",
      "refines": "PDC-36",
      "knock_on": [
        "REQ-52",
        "REQ-53",
        "REQ-54",
        "REQ-55",
        "REQ-56",
        "REQ-57",
        "REQ-58",
        "MSG-15",
        "MSG-16",
        "JRN-05",
        "CAP-06"
      ]
    },
    {
      "id": "PDC-40",
      "kind": "prd-escalation",
      "source_stage": "readiness",
      "q": "Q19"
    },
    {
      "id": "PDC-41",
      "kind": "exposure",
      "source_stage": "readiness",
      "q": "Q15",
      "knock_on": [
        "REQ-03",
        "REQ-38"
      ]
    },
    {
      "id": "PDC-42",
      "kind": "data-flow",
      "source_stage": "readiness",
      "q": "Q20",
      "carried_from": "readiness Q20"
    },
    {
      "id": "PDC-43",
      "kind": "user-visible",
      "source_stage": "readiness",
      "q": "Q21",
      "carried_from": "readiness Q21"
    },
    {
      "id": "PDC-44",
      "kind": "success",
      "source_stage": "outline",
      "q": "Q38"
    },
    {
      "id": "PDC-45",
      "kind": "scope-change",
      "source_stage": "outline",
      "q": "Q16",
      "carried_from": "readiness Q1"
    },
    {
      "id": "PDC-46",
      "kind": "scope-change",
      "source_stage": "outline",
      "q": "Q17",
      "carried_from": "readiness Q2"
    },
    {
      "id": "PDC-47",
      "kind": "scope-change",
      "source_stage": "outline",
      "q": "Q18",
      "carried_from": "readiness Q3"
    },
    {
      "id": "PDC-48",
      "kind": "success",
      "source_stage": "outline",
      "q": "Q19",
      "carried_from": "readiness Q4"
    },
    {
      "id": "PDC-49",
      "kind": "success",
      "source_stage": "outline",
      "q": "Q20",
      "carried_from": "readiness Q5"
    },
    {
      "id": "PDC-50",
      "kind": "exposure",
      "source_stage": "outline",
      "q": "Q21",
      "carried_from": "readiness Q6"
    },
    {
      "id": "PDC-51",
      "kind": "exposure",
      "source_stage": "outline",
      "q": "Q22",
      "carried_from": "readiness Q7"
    },
    {
      "id": "PDC-52",
      "kind": "exposure",
      "source_stage": "outline",
      "q": "Q23",
      "carried_from": "readiness Q8"
    },
    {
      "id": "PDC-53",
      "kind": "exposure",
      "source_stage": "outline",
      "q": "Q24",
      "carried_from": "readiness Q9"
    },
    {
      "id": "PDC-54",
      "kind": "exposure",
      "source_stage": "outline",
      "q": "Q25",
      "carried_from": "readiness Q10"
    },
    {
      "id": "PDC-55",
      "kind": "exposure",
      "source_stage": "outline",
      "q": "Q26",
      "carried_from": "readiness Q11"
    },
    {
      "id": "PDC-56",
      "kind": "exposure",
      "source_stage": "outline",
      "q": "Q27",
      "carried_from": "readiness Q12"
    },
    {
      "id": "PDC-57",
      "kind": "exposure",
      "source_stage": "outline",
      "q": "Q28",
      "carried_from": "readiness Q13"
    },
    {
      "id": "PDC-58",
      "kind": "scope-change",
      "source_stage": "outline",
      "q": "Q29",
      "carried_from": "readiness Q14"
    },
    {
      "id": "PDC-59",
      "kind": "exposure",
      "source_stage": "outline",
      "q": "Q30",
      "carried_from": "readiness Q15"
    },
    {
      "id": "PDC-60",
      "kind": "exposure",
      "source_stage": "outline",
      "q": "Q31",
      "carried_from": "readiness Q16"
    },
    {
      "id": "PDC-61",
      "kind": "exposure",
      "source_stage": "outline",
      "q": "Q32",
      "carried_from": "readiness Q17"
    },
    {
      "id": "PDC-62",
      "kind": "scope-change",
      "source_stage": "outline",
      "q": "Q33",
      "carried_from": "readiness Q18"
    },
    {
      "id": "PDC-63",
      "kind": "exposure",
      "source_stage": "outline",
      "q": "Q34",
      "carried_from": "readiness Q19"
    },
    {
      "id": "PDC-64",
      "kind": "exposure",
      "source_stage": "outline",
      "q": "Q35",
      "carried_from": "readiness Q20"
    },
    {
      "id": "PDC-65",
      "kind": "exposure",
      "source_stage": "outline",
      "q": "Q36",
      "carried_from": "readiness Q21"
    },
    {
      "id": "PDC-66",
      "kind": "success",
      "source_stage": "outline",
      "q": "Q37",
      "carried_from": "readiness Q22"
    },
    {
      "id": "PDC-67",
      "kind": "success",
      "source_stage": "delphi",
      "q": "Q1"
    },
    {
      "id": "PDC-68",
      "kind": "success",
      "source_stage": "delphi",
      "q": "Q2"
    },
    {
      "id": "PDC-69",
      "kind": "success",
      "source_stage": "delphi",
      "q": "Q3"
    },
    {
      "id": "PDC-70",
      "kind": "success",
      "source_stage": "delphi",
      "q": "Q4"
    },
    {
      "id": "PDC-71",
      "kind": "success",
      "source_stage": "delphi",
      "q": "Q5"
    },
    {
      "id": "PDC-72",
      "kind": "assumption",
      "source_stage": "delphi",
      "q": "Q1"
    },
    {
      "id": "PDC-73",
      "kind": "promote",
      "source_stage": "promote",
      "q": "Q23"
    },
    {
      "id": "PDC-74",
      "kind": "scope-change",
      "source_stage": "owner",
      "q": "Q1"
    },
    {
      "id": "PDC-75",
      "kind": "success",
      "source_stage": "owner",
      "q": "Q8"
    },
    {
      "id": "PDC-76",
      "kind": "success",
      "source_stage": "owner",
      "q": "Q10"
    }
  ],
  "challenge": {
    "C1": "asked",
    "C2": "asked",
    "C3": "asked",
    "C4": "asked",
    "C5": "settled",
    "C6": "asked",
    "C7": "asked",
    "C8": "asked",
    "C9": "asked",
    "C10": "asked",
    "C11": "asked",
    "C12": "asked"
  },
  "sources": [
    {
      "artifact": "prd",
      "path": "docs/prd/INIT-HF-001.md",
      "commit": "ab2be77ab7728ad21b31afcf8144f0a44320ae79",
      "status": "signed"
    },
    {
      "artifact": "cr",
      "path": "docs/prd/INIT-HF-001/cr/CR-01.md",
      "commit": "86ab062f98da0cd6b544d3d10e2050a30e191fab",
      "status": "signed"
    },
    {
      "artifact": "cr",
      "path": "docs/prd/INIT-HF-001/cr/CR-02.md",
      "commit": "86ab062f98da0cd6b544d3d10e2050a30e191fab",
      "status": "signed"
    },
    {
      "artifact": "cr",
      "path": "docs/prd/INIT-HF-001/cr/CR-03.md",
      "commit": "5cc0687963f967559a1e6023e14957e91651694c",
      "status": "signed"
    }
  ],
  "callouts": [
    {
      "source": "outline",
      "what": "the outline is on initiative/INIT-HF-001 and is not signed on develop",
      "effect": "the PRD may change if the outline on the work branch is revised before the prd gate"
    },
    {
      "source": "outline",
      "what": "reshape replaced the refuted 30% undelivered kill with 90% or fewer delivered in 8 weeks",
      "effect": "candidate 1 carries the new kill; Delphi and readiness judge it again"
    },
    {
      "source": "assumption",
      "ref": "ASM-03",
      "what": "accepted-risk bet until release",
      "effect": "the meal booking record shows the kill false if 90% or fewer booked meals are delivered in 8 weeks"
    }
  ],
  "promote": {
    "q": "Q23",
    "chosen_n": 1,
    "why": "promote candidate 1"
  },
  "handoff": {
    "stage": "write-grounded-prd",
    "outcome": "grounded"
  },
  "review": {
    "cycle": 1,
    "status": "resolved",
    "entries": [
      {
        "q": "Q8",
        "from": "review guardrail-fit success",
        "answer": "A — Keep decision PDC-05 as the cancel guardrail. The kill and success lines already measure undelivered booked meals; the guardrail measures cancel harm beside them",
        "declared_by": null
      },
      {
        "q": "Q10",
        "from": "review unowned-con Q23-A",
        "answer": "A — Keep assumption ASM-03 as accepted-risk until release. The meal booking record shows it false if 90% or fewer booked meals are delivered in 8 weeks",
        "declared_by": null
      }
    ],
    "comments": [
      "Cancel harm and undelivered harm stay separate counts.",
      "ASM-03 remains an accepted release bet."
    ]
  },
  "grounding": {
    "base": {
      "path": "docs/prd/INIT-HF-001.md",
      "commit": "ab2be77ab7728ad21b31afcf8144f0a44320ae79"
    },
    "crs": [
      {
        "id": "INIT-HF-001/CR-01",
        "approval_commit": "86ab062f98da0cd6b544d3d10e2050a30e191fab",
        "supersedes": []
      },
      {
        "id": "INIT-HF-001/CR-02",
        "approval_commit": "86ab062f98da0cd6b544d3d10e2050a30e191fab",
        "supersedes": []
      },
      {
        "id": "INIT-HF-001/CR-03",
        "approval_commit": "5cc0687963f967559a1e6023e14957e91651694c",
        "supersedes": []
      }
    ],
    "skipped": [],
    "trail": {
      "INIT-HF-001 REQ-02": [
        "INIT-HF-001/CR-01 replace"
      ],
      "INIT-HF-001 REQ-36": [
        "INIT-HF-001/CR-02 replace"
      ],
      "INIT-HF-001 REQ-59": [
        "INIT-HF-001/CR-03 add"
      ]
    },
    "version": 1,
    "supersedes": [
      {
        "document": "base PRD",
        "path": "docs/prd/INIT-HF-001.md",
        "commit": "ab2be77ab7728ad21b31afcf8144f0a44320ae79",
        "digest": "sha256:99f6486177267a43ce5ba2fa9da0a05232193e81575cf320a08904ae824ebc3b"
      },
      {
        "document": "INIT-HF-001/CR-01",
        "path": "docs/prd/INIT-HF-001/cr/CR-01.md",
        "commit": "86ab062f98da0cd6b544d3d10e2050a30e191fab",
        "digest": "sha256:a523c983d4c7b7ef1b23711365f38a2c6dec1cade3ab4458277e2bb1f6d33378"
      },
      {
        "document": "INIT-HF-001/CR-02",
        "path": "docs/prd/INIT-HF-001/cr/CR-02.md",
        "commit": "86ab062f98da0cd6b544d3d10e2050a30e191fab",
        "digest": "sha256:032bef75d4afafb5e668d1c01cd65254005bccae4acdb6afd0f9206549b35e97"
      },
      {
        "document": "INIT-HF-001/CR-03",
        "path": "docs/prd/INIT-HF-001/cr/CR-03.md",
        "commit": "5cc0687963f967559a1e6023e14957e91651694c",
        "digest": "sha256:47729ffb715d1129deb3bbbfb8912e83f9bfb72646ba9a4e831a422d1122a21a"
      }
    ]
  }
}
```
