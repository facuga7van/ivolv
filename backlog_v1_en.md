# Backlog V1 — Ivolv Peptide Protocol App

**Date:** 2026-03-23
**Sources:** Project SOP + PeptidePro competitive audit + Linda's 4 video transcriptions
**Updated:** Full review against transcriptions — issues added, modified, and reprioritized

---

## Epic 1: Infrastructure & Project Setup

### 1.1 — Monorepo initialization
**Size:** S | **Priority:** P0
Create project structure with React + TypeScript (frontend) and Node.js + TypeScript (backend). Configure tsconfig, eslint, prettier, dev scripts. Define folder structure.

### 1.2 — PostgreSQL database setup
**Size:** S | **Priority:** P0
Configure PostgreSQL locally and in staging. Set up migrations (Prisma or Drizzle). Create initial empty schema and seed script.

### 1.3 — Authentication & role system
**Size:** M | **Priority:** P0
Implement auth with JWT or sessions. Two roles: `clinician` (admin) and `patient`. Login, registration, password recovery. Role-based authorization middleware. Patient is linked to the clinic upon registration via invitation.

### 1.4 — CI/CD & deploy pipeline
**Size:** S | **Priority:** P0
Automated deploy pipeline on GitHub Actions. Staging + production. Build, lint, tests, deploy.

### 1.5 — Base PWA
**Size:** S | **Priority:** P1
Manifest.json, basic service worker, icons, meta tags. Installable app from mobile browser. Linda says patients use the app from "your phone and all your other devices."

---

## Epic 2: Patient Management (Clinic Side)

### 2.1 — Patient CRUD
**Size:** M | **Priority:** P0
Create, edit, list, and delete patients. Fields: name, email, phone, date of birth, clinical notes. Search and filters. Linda says: "I normally go in here on patients... and for each patient, this is what I do. I open it up."

### 2.2 — Detailed patient profile
**Size:** S | **Priority:** P0
Individual profile view with: personal data, active protocols, peptides in rest, reconstitution info, adherence history, and assigned vials. This is where Linda manages everything for each patient.

### 2.3 — Patient portal invitation
**Size:** S | **Priority:** P1
Flow to invite a patient by email. Patient receives a link, registers, and gets linked to the clinic.

---

## Epic 3: Protocol Builder (Clinic Side)

### 3.1 — Protocol data model
**Size:** M | **Priority:** P0
Design and create tables: protocol, protocol peptides, titration phases (ramp, maintenance, taper), frequency, dose per time slot, duration, rest period, number of cycles. Must support:
- Different doses per time slot (morning ≠ evening) — PeptidePro only allows custom evening dose, not morning
- Flexible frequency: daily, specific days (e.g., Monday to Friday), every X days
- Multiple doses per day (up to 6x) — Linda: "certain peptides are designed to mimic the pulse of growth hormone... that happens a few times a day"
- Custom products (supplements, drops, not just peptides)

### 3.2 — Protocol builder UI
**Size:** L | **Priority:** P0
Interface to create/edit protocols. Fields:
- Peptide (from library or custom)
- Start date
- Dose per time slot (mg/mcg/mL/IU/custom) with option for different morning vs evening dose
- Frequency (daily, specific days of the week, every X days)
- Number of doses per day (1-6x, not limited to 2 like PeptidePro)
- Duration in days
- Rest period in days
- Number of cycles (or auto-restart vs manual)
- Custom notification time per patient (e.g., "this person wakes up around 7")
- Notes/instructions per peptide (e.g., "take before bed") visible to patient
- Automatic "total peptide needed" calculation on save — Linda: "it calculates how much there is... that's really helpful to me"

### 3.3 — Functional titration (ramp up / ramp down)
**Size:** L | **Priority:** P0
A titration system that WORKS. Configuration:
- Every X days, increase/decrease dose by Y amount
- E.g., "every 5 days increase by 500mcg" → days 1-5: 5mg, days 6-10: 5.5mg, etc.
- Support titration UP (for repair/injury) and DOWN (gradual taper)
- **The current dose must be correctly reflected in ALL views** — in PeptidePro the calendar shows "0 units" with variable dosage, which Linda calls "a huge problem"
- Linda: "it would be a really helpful feature if it actually worked to ramp up the dosage of certain peptides that are utilized for repair"

### 3.4 — Protocol assignment to patient
**Size:** M | **Priority:** P0
Assign a protocol to a patient. Define start date. The protocol automatically generates the dose calendar. On save, it must show the total peptide needed calculation and dates for each phase.

### 3.5 — Automatic active/rest phases
**Size:** L | **Priority:** P0
Configure complete cycles: X days active → Y days rest → restart. Two modes:
- **Auto-restart:** cycle repeats N times automatically. Linda: "if I know this person is going to do this product 3 times, I can start and stop 3 times and I don't have to touch it for 3 months"
- **Manual restart:** clinic receives an alert when rest ends and decides whether to restart (for peptides requiring check-in, e.g., tesamorelin which causes water retention, or peptides with possible histamine reactions)
- Linda: "for people that have calls twice a month I take those things out of rest manually when I see fit"
- "That is possible for some peptides that are very safe to use. Some other peptides we must have a check-in."

### 3.6 — Peptides in rest shelf
**Size:** M | **Priority:** P0
"Peptides in rest" section within the patient profile. Linda uses it as a shelf: "I use this as a shelf because when I have the consultations I choose what comes in and out of rest." Show:
- List of inactive peptides with days in rest
- Quick action "start new cycle" to reactivate
- Accessible reconstitution info (for when the patient opens a second vial)

### 3.7 — Customizable peptide library
**Size:** S | **Priority:** P1
Peptide CRUD with custom name (clinic's own branding), generic name, and description that patients can read. Linda: "these are the standard names, but some peptides because it's our brand have our brand names. They have descriptions and people can read about it."

### 3.8 — Multi-peptide protocols (stacking)
**Size:** M | **Priority:** P1
Support protocols with multiple peptides, each with independent dose, frequency, and phases.

### 3.9 — Sync peptide schedules
**Size:** S | **Priority:** P2
Align start dates and times for multiple peptides in a protocol. In PeptidePro it's confusing — doesn't let you choose whether to sync just morning, just evening, or both. Do it right.

### 3.10 — Protocol templates
**Size:** S | **Priority:** P2
Save protocols as reusable templates. Clinic template library.

---

LO DEJE ACA




## Epic 4: Reconstitution Calculator

### 4.1 — Dose calculator
**Size:** M | **Priority:** P0
Inputs: syringe size (0.3mL/30U, 0.5mL/50U, 1.0mL/100U), vial quantity (mg), bacteriostatic water volume (mL), desired dose. Outputs: units to draw on syringe, concentration (mg/mL), total doses per vial. Linda demonstrates: "vial size is 50mg, 1mL of backwater, dose of 5mg = 10 units, 10 doses."

### 4.2 — Syringe visualization
**Size:** M | **Priority:** P0
Visual rendering of the syringe showing exactly where to draw. Visible unit markings. Linda in video 2: "I can't really see 1 unit. So what happens if I add 2mL of water? Now I see 2 units, so I can actually see it." — visualization must be clear even for small doses.

### 4.3 — Unit toggle mg/mcg/IU/mL/custom
**Size:** XS | **Priority:** P0
Conversion between all units Linda uses. "I can choose here between milligrams, micrograms, MLs, IUs or have a custom."

### 4.4 — Reconstitution integrated in protocol
**Size:** S | **Priority:** P0
When Linda sets up a protocol, the reconstitution info is automatically shown to the patient in their "current protocol" view. Linda: "the most important piece of information for your current protocol section is here — this is how you know how much to reconstitute with." Patients check this every time they open a new vial.

### 4.5 — Order calculator
**Size:** S | **Priority:** P2
Given a protocol, calculate how many vials the patient needs. Input in **days** (not just weeks). Linda: "I like to do days." Used ~1x/month but useful for planning purchases and splitting vials between phases.

### 4.6 — Blend calculator (multi-peptide)
**Size:** M | **Priority:** P3
Calculate proportions for mixing multiple peptides in one vial. Linda uses it ~1x per month and warns that "the pH of the products have to be compatible, otherwise they aggregate together and make a total new compound."

---

## Epic 5: Vial Inventory Management

### 5.1 — Automatic run-out date calculation
**Size:** M | **Priority:** P1
Automatically calculate when each vial runs out based on the already-configured protocol. Linda: "I already spent 5 minutes setting up the protocol and telling the program what date we're going to start, how much is in the bottle, how many days they're going to take it — so it's very easy to calculate the run-out date but this is manual. So I don't use it." **Our version calculates this automatically without additional input.**

### 5.2 — Vial depletion alerts
**Size:** S | **Priority:** P1
Notify patient and clinic X days before estimated run-out. Email + push notification. Linda: "we're going to do it 5 days before and it says your vial is expected to run out, please contact your clinic to arrange a refill." In our app this is automatic, not manual.

### 5.3 — Automatic dose deduction
**Size:** S | **Priority:** P2
When a patient marks a dose as taken, automatically deduct from the vial's inventory. Show remaining doses.

---

## Epic 6: Patient Dashboard (B2C)

### 6.1 — Unified daily dashboard
**Size:** L | **Priority:** P0
Patient's main view: what to take today, how much (in units), when. **ONE single source of truth** — no "today's schedule" vs "calendar" with different doses like in PeptidePro. Linda had to make training videos to explain this inconsistency to her patients. In our app: a single dashboard shows the CURRENT correct dose (including titration), the patient taps to mark as taken (turns green), and sees their daily progress.

### 6.2 — Mark dose as taken
**Size:** S | **Priority:** P0
Tap to log dose → turns green. Automatic timestamp. Linda: "all they require to do is to tap on it, it goes green." Option to add notes.

### 6.3 — Syringe visualization in dashboard
**Size:** M | **Priority:** P0
For each dose of the day, show the visual syringe with the exact amount to draw. Integrated with the reconstitution configured in the protocol. Patient doesn't have to do any calculations.

### 6.4 — Patient calendar view
**Size:** M | **Priority:** P0
Monthly calendar where the patient sees past doses (green = taken) and future ones. Linda: "the calendar is extremely important for your protocol because this is where you will know what to take and when." Patient CANNOT see beyond the current phase (deliberate — Linda evaluates period by period).

### 6.5 — Current protocol & reconstitution
**Size:** S | **Priority:** P0
Section in the patient profile showing all products in their protocol (active + in rest) with reconstitution info. Linda: "when you open the second bottle, this is where you can double check how much to reconstitute it with."

### 6.6 — Daily patient notes (Today's Insight)
**Size:** S | **Priority:** P1
Field for the patient to write daily observations + quick keyword selection (e.g., energy, nausea, sleep). Linda reviews these during bi-weekly consultations. **Unlike PeptidePro, notify the clinic if the patient uses alert keywords** (e.g., "nausea", "swelling").

### 6.7 — Dose history
**Size:** M | **Priority:** P1
History view: all past doses with filter by date, peptide, range. Status (taken/skipped/late).

### 6.8 — Export history to PDF
**Size:** S | **Priority:** P2
Generate downloadable PDF with injection history for medical records.

---

## Epic 7: Notifications & Reminders

### 7.1 — Dose push/email reminders
**Size:** M | **Priority:** P1
Notifications when it's time for a dose. **Custom schedule per patient** — Linda configures based on when each person wakes up: "this person wakes up around 7 so she'll get that." Timezone handling.

### 7.2 — Configurable clinic notifications
**Size:** M | **Priority:** P1
Linda can send manual notifications to patients (e.g., "hey, you forgot your dose") and configure automatic rules/triggers. Linda: "I can set up rules and triggers of when it's going to send the notifications."

### 7.3 — Google Calendar sync
**Size:** L | **Priority:** P1
Integrate with Google Calendar API. Create events for each protocol dose. Automatically update if the protocol or titration changes.

### 7.4 — Vial depletion reminders
**Size:** S | **Priority:** P2
Automatic notification when a vial is close to run-out (calculated from the protocol, not manual).

---

## Epic 8: Adherence Monitoring (Clinic Side)

### 8.1 — Clinic home dashboard
**Size:** M | **Priority:** P0
Main screen when opening the app as a clinic. Popup/section with patients whose rest phase has ended and need a decision (restart or not). Linda: "as soon as we open, we get this pop-up — these are people that have rest phase completed. So I can restart it from here. I can see it for everybody."

### 8.2 — Weekly snapshot summary
**Size:** M | **Priority:** P1
Overview of the entire clinic: active patients, in rest, completed, running low, out of stock. With actions: navigate to each patient's detail, see who-takes-what calendar, rest start/end dates, run-out dates. Linda discovered this new feature in PeptidePro during the video and reacted: "This is pretty good. This is totally new guys. I have not seen this before." — she loved it. **In our app, you can also take action from here** (PeptidePro doesn't: "Can I touch anything? No.").

### 8.3 — Per-patient adherence dashboard
**Size:** M | **Priority:** P1
For each patient: compliance percentage, doses taken vs expected, current streak, progress per product.

### 8.4 — All-patients adherence overview
**Size:** M | **Priority:** P1
Table with all patients and their compliance level. Filters and sorting (see who needs attention first).

### 8.5 — Non-compliance alerts
**Size:** S | **Priority:** P2
Notify the clinic when a patient hasn't logged a dose in X days.

---

## Epic 9: Clinic Configuration

### 9.1 — Clinic profile & branding
**Size:** S | **Priority:** P1
Name, logo, website, banner. The logo appears in the patient view. Linda complains that in PeptidePro it "looks really tiny." Make the branding look professional.

### 9.2 — Learning resources for patients
**Size:** M | **Priority:** P2
The clinic can upload guides, videos, and educational resources that patients see in a "Learn" section. Linda already has content: reconstitution guides, injection guides, instructional videos. "We can add things... people can learn and they can see all these resources."

### 9.3 — Clinical notes per patient
**Size:** S | **Priority:** P1
The clinic can add instructions visible to the patient per peptide (e.g., "take before bed"). Also internal notes only visible to the clinic. Linda: "notes, for example, adding extra instructions — take before bed." In PeptidePro she doesn't even know where the patient sees them.

---

## Epic 10: UX & Polish

### 10.1 — Design system & base components
**Size:** M | **Priority:** P0
Color palette, typography, reusable components (buttons, inputs, cards, modals, tables). Clean and professional UI. Mobile-first for the patient side.

### 10.2 — Responsive design
**Size:** S | **Priority:** P0
The entire app works well on mobile, tablet, and desktop. Mobile-first for the patient side, desktop-optimized for the clinic side.

### 10.3 — Patient onboarding
**Size:** M | **Priority:** P2
Guided flow when a patient registers: welcome, app explanation, initial setup. Replaces the training videos Linda had to make to explain PeptidePro.

### 10.4 — Dark mode
**Size:** XS | **Priority:** P3
Dark theme support.

---

## Summary by Priority

| Priority | Description | Issues |
|----------|-------------|--------|
| **P0** | MVP — minimum to replace PeptidePro | 1.1, 1.2, 1.3, 1.4, 2.1, 2.2, 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 4.1, 4.2, 4.3, 4.4, 6.1, 6.2, 6.3, 6.4, 6.5, 8.1, 10.1, 10.2 (24 issues) |
| **P1** | Full V1 | 1.5, 2.3, 3.7, 3.8, 5.1, 5.2, 6.6, 6.7, 7.1, 7.2, 7.3, 8.2, 8.3, 8.4, 9.1, 9.3 (16 issues) |
| **P2** | Nice-to-have / Early V2 | 3.9, 3.10, 4.5, 5.3, 6.8, 7.4, 8.5, 9.2, 10.3 (9 issues) |
| **P3** | V2+ | 4.6, 10.4 (2 issues) |

## Summary by Size

| Size | Count | Value per issue | Estimated total value |
|------|-------|-----------------|----------------------|
| XS | 2 | $15 | $30 |
| S | 16 | $35 | $560 |
| M | 19 | $75 | $1,425 |
| L | 5 | $125 | $625 |
| XL | 0 | $250 | $0 |
| **Total** | **42 issues** | — | **$2,640** |

---

## Features Excluded from V1

Validated against Linda's videos — features that exist in PeptidePro but are NOT needed:

| Feature | Reason for exclusion |
|---------|---------------------|
| Interaction Checker | Linda never used it: "I've never used this. I don't know how it works." |
| Secure Messaging / Chat | Doesn't send notifications to CRM. Linda uses Slack/Telegram. "We don't receive notifications." Chat monitored only weekly. |
| Marketplace / Store Links | Not applicable — the clinic doesn't resell |
| Wellness Quiz (70 questions) | Linda assigns protocols manually |
| Weight Tracker | "Nobody uses it. I don't use it. I track the weight in Chronometer instead." |
| Blend Calculator | ~1x/month, moved to P3 |
| Inventory with Excel upload | "We don't use it. I would like to keep inventory on the CRM." |
| Bundles | "I've never used this." |
| Built-in FAQ / Encyclopedia | Linda uploads her own resources. Better to give her a learning resources CMS (9.2) |

---

## Key Differentiators vs PeptidePro

| PeptidePro Problem | Our Solution |
|--------------------|-------------|
| Broken titration ("it doesn't work") | Functional titration with ramp up/down, correctly reflected in all views |
| Inconsistent doses across views ("huge problem") | Single source of truth — unified dashboard |
| Max 2 doses/day | Flexible frequency up to 6x/day |
| Manual inventory ("I don't use it") | Automatic run-out calculation from protocol |
| Manual cycle restart every time | Configurable auto-restart with N cycles |
| Notes without notification to clinic | Alert keywords that notify the clinic |
| Only custom evening dose, not morning | Independent dose per time slot |
| Snapshot summary with no actions ("Can I touch anything? No") | Snapshot with direct actions |
| Generic peptide names | Customizable library with own branding |
| Training videos needed to explain the app | Intuitive UX + guided onboarding |

---

## Suggested Cycle Plan

| Cycle | Week | Focus | Issues |
|-------|------|-------|--------|
| **1** | 1 | Infrastructure + Design system + Patients | 1.1, 1.2, 1.3, 1.4, 10.1, 10.2, 2.1, 2.2 |
| **2** | 2 | Protocol builder (core) | 3.1, 3.2, 3.4, 3.5 |
| **3** | 3 | Titration + Phases + Calculator | 3.3, 3.6, 4.1, 4.2, 4.3, 4.4 |
| **4** | 4 | Patient dashboard + Calendar | 6.1, 6.2, 6.3, 6.4, 6.5 |
| **5** | 5 | Clinic dashboard + Adherence | 8.1, 8.2, 8.3, 8.4 |
| **6** | 6 | Notifications + Auto inventory | 7.1, 7.2, 5.1, 5.2 |
| **7** | 7 | Google Calendar + Library + Branding | 7.3, 3.7, 3.8, 9.1 |
| **8** | 8 | Polish, P2s, integration testing | PWA, patient notes, onboarding, bug fixes |

*Note: every cycle must deliver something shippable that Linda can see and test.*
