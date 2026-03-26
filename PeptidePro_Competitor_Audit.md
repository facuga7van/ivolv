# PeptidePro Competitor Audit

**Date:** 2026-03-23
**Source:** https://www.peptidepro.app
**Developer:** ROSCODE TECH (PTY) LTD
**Contact:** contact@peptidepro.app
**Platforms:** Web (Next.js PWA), iOS (App Store), Android (Google Play)
**Pricing:** Free (app store listing shows Free; no public pricing page found for clinic/premium tiers)
**Category:** Education (App Store classification), Age Rating: 18+

---

## Executive Summary

PeptidePro positions itself as "Your all-in-one peptide tool" -- a comprehensive peptide companion for both individual users and clinicians. The platform spans two distinct user types:

1. **Individual users / Patients** -- track protocols, calculate doses, manage inventory, get reminders, and learn about peptides.
2. **Clinicians / Clinics** -- manage patient protocols, monitor adherence, view analytics/reporting, create personalized store links, and share protocols with patients.

The web app is built with Next.js, supports dark mode, is mobile-optimized as a Progressive Web App (PWA), and uses Google Tag Manager + Google Ads conversion tracking for marketing.

The app has partnerships/integrations with **BioLongevity Labs** and **LIMITLESS Biotech** as peptide marketplace partners.

---

## Feature Inventory

### 1. DOSAGE CALCULATOR

| Attribute | Detail |
|-----------|--------|
| **What it does** | Calculates the exact volume to draw in a syringe based on peptide concentration. User enters substance amount (vial size), bacteriostatic water volume, and desired dose. Outputs: peptide dose, syringe draw amount (in units), total doses per vial, and concentration (mg/mL). |
| **Inputs** | Syringe size (0.3mL/30U, 0.5mL/50U, 1.0mL/100U, custom), Vial quantity (5mg, 10mg, 20mg, 100mg, custom), Bacteriostatic water volume (1.0mL, 2.0mL, 3.0mL, 5.0mL, custom), Dose amount (100mcg, 250mcg, 500mcg, custom) |
| **Unit support** | Milligrams (mg) and micrograms (mcg) toggle |
| **Visual syringe** | Graphical representation of syringe with unit markings showing exactly where to draw |
| **Dose splitting** | Enter number of splits to get per-injection amounts automatically |
| **Profile saving** | Save custom calculator configurations for reuse |
| **Info tooltips** | Contextual help on each input field |
| **User type** | Patient & Clinician |
| **Complexity** | **M** (Medium) -- requires math engine, visual syringe rendering, unit conversions, profile persistence |

---

### 2. ORDER CALCULATOR

| Attribute | Detail |
|-----------|--------|
| **What it does** | Helps users calculate how many vials to order based on their protocol (dose, frequency, duration). Determines purchasing quantities. |
| **User type** | Patient & Clinician |
| **Complexity** | **S** (Small) -- arithmetic based on protocol parameters |

---

### 3. INTERACTION CHECKER

| Attribute | Detail |
|-----------|--------|
| **What it does** | Checks for potential interactions between peptides. Safety verification tool that warns users about combining incompatible peptides. |
| **User type** | Patient & Clinician |
| **Complexity** | **L** (Large) -- requires curated database of peptide interactions, safety data, and rule engine |

---

### 4. BLEND CALCULATOR

| Attribute | Detail |
|-----------|--------|
| **What it does** | Calculates proportions for mixing multiple peptides into a single vial (blend). Maintains dosing accuracy for each compound when combining peptides. |
| **User type** | Patient & Clinician |
| **Complexity** | **M** (Medium) -- multi-peptide math with concentration ratios |

---

### 5. WEIGHT TRACKER

| Attribute | Detail |
|-----------|--------|
| **What it does** | Tracks body weight over time to monitor progress during peptide protocols. Likely includes charts/graphs for trend visualization. |
| **User type** | Patient |
| **Complexity** | **S** (Small) -- data entry, storage, basic charting |

---

### 6. CALENDAR / SCHEDULING

| Attribute | Detail |
|-----------|--------|
| **What it does** | Protocol scheduling calendar for tracking injection days, doses, and timing. Central hub for viewing upcoming and past doses. Integrated with reminders. |
| **User type** | Patient & Clinician |
| **Complexity** | **L** (Large) -- calendar UI, recurring events, protocol-aware scheduling, notification integration |

---

### 7. DAILY REMINDERS / NOTIFICATIONS

| Attribute | Detail |
|-----------|--------|
| **What it does** | Automated push notifications / reminders for peptide doses. Helps improve adherence by alerting users when it is time for their next dose. |
| **User type** | Patient |
| **Complexity** | **M** (Medium) -- push notification infrastructure, scheduling engine, timezone handling |

---

### 8. INVENTORY MANAGEMENT

| Attribute | Detail |
|-----------|--------|
| **What it does** | Track and manage peptide inventory including: quantities on hand, batch numbers, and expiration dates. Helps users know when to reorder and ensures traceability. |
| **User type** | Patient & Clinician |
| **Complexity** | **M** (Medium) -- CRUD for inventory items, expiration tracking, batch management |

---

### 9. HISTORY / INJECTION LOGGING

| Attribute | Detail |
|-----------|--------|
| **What it does** | Logs daily peptide usage history. View tracking records over time with filtering by: all history, specific date, or date range. |
| **Export** | PDF export of historical records |
| **User type** | Patient & Clinician |
| **Complexity** | **M** (Medium) -- event logging, date filtering, PDF generation |

---

### 10. PEPTIDE ENCYCLOPEDIA

| Attribute | Detail |
|-----------|--------|
| **What it does** | Comprehensive database/reference of peptides with detailed information about each peptide. Educational resource for users to learn about different peptides, their uses, mechanisms, dosing guidelines, and benefits. |
| **User type** | Patient & Clinician |
| **Complexity** | **L** (Large) -- content management system, searchable database, curated medical/scientific content |

---

### 11. ADVANCED PROTOCOLS

| Attribute | Detail |
|-----------|--------|
| **What it does** | Pre-built or curated advanced peptide protocol guides for experienced users. Likely includes stacking protocols, cycling recommendations, and goal-specific regimens. |
| **User type** | Patient & Clinician |
| **Complexity** | **M** (Medium) -- content creation, protocol templates, structured data |

---

### 12. PROTOCOL CREATION & SHARING (Clinician)

| Attribute | Detail |
|-----------|--------|
| **What it does** | Clinicians can create custom peptide protocols and share them directly with their patients. Patients receive the protocol in their app/portal with all dosing details pre-configured. |
| **User type** | Clinician (creator) / Patient (receiver) |
| **Complexity** | **XL** (Extra Large) -- protocol builder, sharing mechanism, clinic-patient relationship model, permissions |

---

### 13. PATIENT TRACKING & ADHERENCE MONITORING (Clinician)

| Attribute | Detail |
|-----------|--------|
| **What it does** | Clinicians can track patient progress, monitor adherence to prescribed protocols, and see which patients are following their regimens. Provides visibility into whether patients are taking doses on time. |
| **User type** | Clinician |
| **Complexity** | **XL** (Extra Large) -- multi-tenant patient management, adherence algorithms, dashboard |

---

### 14. ANALYTICS & REPORTING (Clinician)

| Attribute | Detail |
|-----------|--------|
| **What it does** | Comprehensive analytics and reporting tools that visualize patient outcomes. Clinicians can see aggregated data, trends, and results across their patient base. |
| **User type** | Clinician |
| **Complexity** | **XL** (Extra Large) -- data aggregation, visualization, reporting engine, charts/dashboards |

---

### 15. PATIENT PORTAL

| Attribute | Detail |
|-----------|--------|
| **What it does** | Dedicated portal for patients to access their prescribed peptide regimens, view protocols assigned by their clinician, track their own progress, and communicate with their provider. |
| **User type** | Patient (linked to clinic) |
| **Complexity** | **L** (Large) -- authenticated portal, role-based access, protocol display, data sync with clinic side |

---

### 16. PERSONALIZED STORE LINKS (Clinician)

| Attribute | Detail |
|-----------|--------|
| **What it does** | Clinicians can create personalized store links for patients to purchase recommended peptides. Integrated with partner marketplaces (BioLongevity Labs, LIMITLESS Biotech). Likely includes referral/affiliate tracking. |
| **User type** | Clinician |
| **Complexity** | **L** (Large) -- marketplace integration, link generation, affiliate tracking, partner APIs |

---

### 17. PEPTIDE MARKETPLACE / PARTNERSHIPS

| Attribute | Detail |
|-----------|--------|
| **What it does** | Integration with peptide suppliers (BioLongevity Labs, LIMITLESS Biotech) allowing users to browse and purchase peptides directly through or from the app. |
| **User type** | Patient & Clinician |
| **Complexity** | **L** (Large) -- partner integrations, product catalog, external links/embedded stores |

---

### 18. WELLNESS QUIZ / ONBOARDING

| Attribute | Detail |
|-----------|--------|
| **What it does** | 70-question onboarding quiz that helps users identify their primary wellness goals and personalizes their peptide experience. First question asks "What's your main wellness goal?" with options: healing/gut repair, inflammation/immune, focus/mood/stress, muscle/fat/recovery, skin/anti-aging, energy/longevity. Results likely drive personalized peptide recommendations. |
| **User type** | Patient |
| **Complexity** | **M** (Medium) -- questionnaire engine, recommendation logic, onboarding flow |

---

### 19. GETTING STARTED GUIDE

| Attribute | Detail |
|-----------|--------|
| **What it does** | Comprehensive educational onboarding guide with 10 sections: About Peptides, Getting Started, Baseline Labs, Essential Supplies, How to Calculate Peptide Order, Reconstitution Guide, Injection Guide, Storage, Best Practices, Final Thoughts. |
| **User type** | Patient |
| **Complexity** | **S** (Small) -- static/semi-static educational content |

---

### 20. PEPTIDE CHEAT SHEET

| Attribute | Detail |
|-----------|--------|
| **What it does** | Quick-reference guide for peptide information -- likely a condensed, printable/viewable summary of key peptides, doses, and protocols. Labeled as "foh-guides" internally. |
| **User type** | Patient & Clinician |
| **Complexity** | **XS** (Extra Small) -- static content/PDF |

---

### 21. FAQ / EDUCATIONAL CONTENT

| Attribute | Detail |
|-----------|--------|
| **What it does** | Frequently asked questions covering foundational peptide topics: What are peptides? Benefits? Are they steroids? Difference from hormones? Who is a good candidate? Side effects? How quickly do they work? Other uses? |
| **User type** | Patient |
| **Complexity** | **XS** (Extra Small) -- static content |

---

### 22. SECURE MESSAGING (Clinician-Patient)

| Attribute | Detail |
|-----------|--------|
| **What it does** | Secure messaging/communication platform between clinicians and patients. Direct communication channel within the app. |
| **User type** | Clinician & Patient |
| **Complexity** | **XL** (Extra Large) -- real-time messaging, encryption, notification delivery, conversation history |

---

### 23. USER AUTHENTICATION & PROFILES

| Attribute | Detail |
|-----------|--------|
| **What it does** | User account system with login/registration. Profile management with saved preferences, calculator configurations, and personal data. |
| **User type** | Patient & Clinician |
| **Complexity** | **M** (Medium) -- auth system, profile CRUD, role management |

---

### 24. DARK MODE / THEME SUPPORT

| Attribute | Detail |
|-----------|--------|
| **What it does** | Dark theme as default with theme preference support. Modern, clean UI design. |
| **User type** | All |
| **Complexity** | **XS** (Extra Small) -- CSS theming |

---

### 25. PROGRESSIVE WEB APP (PWA)

| Attribute | Detail |
|-----------|--------|
| **What it does** | Installable web app with manifest.json, service worker, offline capabilities. Mobile-optimized with fixed viewport scaling. |
| **User type** | All |
| **Complexity** | **S** (Small) -- PWA configuration, service worker |

---

## Feature Summary by Complexity

| Complexity | Count | Features |
|------------|-------|----------|
| **XS** | 3 | Cheat Sheet, FAQ, Dark Mode |
| **S** | 4 | Order Calculator, Weight Tracker, Getting Started Guide, PWA |
| **M** | 7 | Dosage Calculator, Blend Calculator, Reminders, Inventory, History/Logging, Advanced Protocols, Onboarding Quiz, Auth/Profiles |
| **L** | 5 | Interaction Checker, Calendar, Encyclopedia, Patient Portal, Store Links, Marketplace |
| **XL** | 4 | Protocol Creation & Sharing, Patient Tracking/Adherence, Analytics/Reporting, Secure Messaging |

---

## Feature Summary by User Type

### Patient-Facing Features
1. Dosage Calculator
2. Order Calculator
3. Blend Calculator
4. Weight Tracker
5. Calendar/Scheduling
6. Daily Reminders
7. Inventory Management
8. History/Injection Logging (with PDF export)
9. Peptide Encyclopedia
10. Advanced Protocols
11. Wellness Quiz/Onboarding
12. Getting Started Guide
13. Cheat Sheet
14. FAQ
15. Patient Portal (clinic-linked)
16. Marketplace access
17. Secure Messaging (with clinician)

### Clinician-Facing Features
1. Protocol Creation & Sharing
2. Patient Tracking & Adherence Monitoring
3. Analytics & Reporting Dashboards
4. Personalized Store Links
5. Dosage Calculator
6. Interaction Checker
7. Blend Calculator
8. Inventory Management
9. Encyclopedia
10. Secure Messaging (with patients)

---

## Technical Stack

- **Frontend Framework:** Next.js (React)
- **Deployment:** Web (PWA), iOS native, Android native
- **Analytics:** Google Tag Manager (GTM-K888P5B7), Google Ads (AW-17046408348)
- **Mobile:** Native apps via ROSCODE TECH (likely React Native or separate builds)
- **iOS App Size:** 20 MB
- **iOS Minimum:** iOS 13.0
- **Privacy:** Developer states "no data collected" (per App Store listing -- likely refers to the standalone calculator app, not the full web platform)

---

## Marketplace Partners

| Partner | Type |
|---------|------|
| BioLongevity Labs | Peptide supplier (USA-made, third-party tested research peptides) |
| LIMITLESS Biotech | Peptide supplier (cognitive/neuroprotective focus) |

---

## Competitive Landscape (Other Apps in This Space)

| App | Key Differentiator |
|-----|-------------------|
| SHOTLOG | Smart protocol management, transformation tracking |
| The Pep Planner | Injection logging, vial tracking, smart scheduling |
| PepTracker | Protocol templates, editable schedules |
| MyPeptideApp | Free, health metrics tracking |
| PeptideCalc.io | GLP-1 presets, scheduling with reminders |
| Peptide Calculator PRO | Standalone calculator |

---

## Key Observations for Building a Replacement

1. **Two-sided platform**: The most complex and valuable part is the clinic-patient relationship layer (protocol sharing, adherence monitoring, analytics, messaging). This is the main differentiator vs simple calculator apps.

2. **Calculator is table stakes**: Every competitor has a dosage calculator. The syringe visualization and dose splitting are nice-to-have polish features.

3. **Content is a moat**: The encyclopedia, advanced protocols, getting started guide, and quiz represent significant content investment that takes time to replicate.

4. **Marketplace integration is a revenue model**: The personalized store links and partner integrations (BioLongevity Labs, LIMITLESS Biotech) suggest an affiliate/referral revenue model for clinicians.

5. **Onboarding quiz drives personalization**: The 70-question wellness quiz is a sophisticated onboarding mechanism that likely drives peptide recommendations and protocol suggestions.

6. **PDF export matters**: Patients and clinicians want to export their history -- likely for medical records, insurance, or personal tracking.

7. **Mobile-first but web-based**: PWA approach allows single codebase across platforms, but they also maintain native app store presence (even if the native apps are simpler calculator-only versions).

8. **No visible pricing page**: The platform either operates on a freemium model, charges clinics privately, or monetizes through marketplace partnerships rather than subscription fees.

---

## Sources

- [PeptidePro Main Site](https://www.peptidepro.app)
- [PeptidePro for Clinicians](https://www.peptidepro.app/for-clinicians)
- [PeptidePro on App Store](https://apps.apple.com/us/app/peptidepro/id6757382376)
- [PeptidePro on Google Play](https://play.google.com/store/apps/details?id=com.roscodetech.peptidepro)
- [PeptidePro Facebook](https://www.facebook.com/p/PeptidePro-App-61575797727420/)
- [BioLongevity Labs](https://biolongevitylabs.com/)
