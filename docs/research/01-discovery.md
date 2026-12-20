# Phase 1 — Discovery report

Date: 2026-12-20 · Deadline: 2026-12-31 (11 days)

Method: official pages read in a real (rendered) browser and by HTTP fetch. Labels used below:
**[Observed]** = seen on the live site this session · **[Hypothesis]** = inference that needs user testing · **[Benchmark]** = established public design principle, not re-verified this session.

---

## 1. Competition rules (verified on challenge.gov.bd, rendered)

Source: https://challenge.gov.bd/challenges/uichallenge and its FAQ.

- **Organizer:** Aspire to Innovate (a2i), ICT Division. Window 7 Dec – 31 Dec 2026.
- **Eligibility:** currently enrolled university students in Bangladesh or registered freelancers (freelancers.gov.bd); individual or team of max 3; team leader submits.
- **Key considerations (the only stated design criteria):**
  1. Desktop + mobile versions of the homepage and one inner page.
  2. Modern, card-based and tile-based design concepts.
  3. Service information presented simply, clearly, user-friendly.
  4. Accessibility and usability for all citizens, particular consideration for persons with disabilities.
- **Deliverables:** 4 designs as **editable Figma files**; one **PDF with exactly 4 pages**; Figma share link set to **"Anyone with the link – Can view"**; all text and elements clearly legible.
- **Target site:** FAQ 7: no site is prescribed — "any existing government website in Bangladesh".
- **Evaluation:** "experienced jury panel". **No published criteria or weights.** We must not invent any.
- **Other terms:** original work only; a2i may exhibit designs (with notice); multiple submissions allowed but only the latest is evaluated; free to enter.
- **Not specified:** AI-tool policy, artboard sizes, file naming, whether a coded build is valued. A coded build is our own addition, not a requirement.

## 2. Candidate audit

### 2.1 myGov — https://www.mygov.bd/ (national one-stop G2C/G2B/G2G service portal, by a2i)

[Observed]
- **Purpose:** tagline "এক ঠিকানায় সরকারি সেবা" (government services at one address). Audience spans citizens, officials, and "assistants" filing on behalf of others.
- **Service discovery:** search box, then three parallel facets — by sector (সেবা খাত), by ministry/office (মন্ত্রণালয়/দপ্তর), by recipient (সেবাগ্রহীতা) — plus an e-ticketing link. Seven sector tiles on home; tile images all alt="service".
- **Directory overload:** the first sector page renders **111 service links** in one list. Most are near-duplicate trade-licence variants (new / renewal / duplicate × commodity: gold, cloth, cement, cigarettes, salt…). One title runs to ~40 words. No grouping, no counts, no filter by intent ("get / renew / replace").
- **Header:** two login types, repeated login + registration links; "দাপ্তরিক লগইন" is `href="#"` on inner pages. Login dropdown exposes back-office systems (Apostille, e-Filing/Nothi, File Tracker, Workflow) to citizens.
- **Service detail page** (sample: ক্ষুদ্র নৃগোষ্ঠীর প্রত্যয়ন / সনদ, BDGS-1689524092): shows required documents, fee (বিনামূল্যে), time (৩০ কর্মদিবস), form-filling rules, and an "আবেদন করুন" button. **Missing:** who is eligible, which office decides, steps of the process, what happens after submission, where to get each document, help contact.
- **Save-vs-submit trap:** rule 2 warns that a *saved* application is **not received** by the office unless the user separately presses a submit button — and the same paragraph names that button two different ways ("আবেদন দপ্তরে দাখিল করুন" / "দপ্তরে আবেদন দাখিল করুন"). A design problem written into the help text.
- **Accessibility:** `<html>` has **no `lang`**; viewport is `user-scalable=no` (**blocks pinch-zoom**, conflicts with WCAG 1.4.4 Resize Text); directory page has **no `<h1>`**; **117 of 120 images lack alt**; skip link targets the search block, not main content; several icon-only links have no text. There is an overlay accessibility widget (monochrome, invert, big cursor, "Download Screen Reader") — an overlay is not a substitute for accessible markup.
- **Mobile (375 px):** no horizontal overflow; most tap targets ≥24 px. On load, a **password-policy modal covers the homepage** before a citizen can search. 49 script tags.
- **Language:** Bangla default with "বাংলা / ENG" toggle; English-only strings remain in Bangla mode (footer description, shortcut modal, accessibility menu). Spelling inconsistencies ("রেজিস্ট্রশন", এ্যাপ/অ্যাপ).
- **Console:** CSP blocks the embedded chatbot frame (`chatbot.stage.mygov.bd`) — an error on every page.

### 2.2 Grievance Redress System — http://www.grs.gov.bd/

[Observed] Complaint filing (citizen / staff / anonymous), tracking by mobile + tracking number, appeal, feedback, citizen's charter, forms; 21-item FAQ. Bangla only (the "বাংলা" control is a dead `javascript:` link). Jargon (অনিক, সেল). Dead social icons ("coming soon"). Footer © 2017. **Contradictory deadlines across its own pages** (complaint resolution: 30 working days vs 60 days vs three months; appeal: 20 vs 30 days vs one month). Office selector empty / stuck loading on /services.do. Icon images with empty alt.

### 2.3 National Helpline 333 — https://333.gov.bd/

[Observed] Hotline information + English complaint form + "track complaint". English is the default language for a national helpline. Duplicated/misspelled categories ("Harrasment"/"Harassment"). Unlabelled, unsourced stats. Hero copy "Seamless Solutions / IVR Call Center Excellence".
**Security finding:** the homepage markup contains hidden (`display:none`, `rel="dofollow"`) links to third-party gambling domains — consistent with SEO-spam injection. Verified in a rendered browser. Out of scope for design, but should be reported to the site owner (a2i: innovation@a2i.gov.bd is the contest contact; 333 lists its own contact).

### 2.4 Nagorik Sheba — https://nagoriksheba.gov.bd/

[Observed] Despite the title "Single Window for All Citizen Services", the rendered homepage is a programme page recruiting **local service-centre entrepreneurs** (উদ্যোক্তা নিবন্ধন): login, entrepreneur registration, a promotional modal. No citizen-facing service list. A 401 resource error on load. Audience is operators, not citizens → weak fit.

### 2.5 ekPay — https://ekpay.gov.bd/

[Observed] Bill-payment gateway (electricity, water, gas, internet, telephone, e-service). English-first marketing copy ("Your Utility Bill is Easier to Pay than Ever.."), stats band, a testimonial, bill lookup form. Narrow single job (pay a bill); payment flows are third-party-integrated. Moderate fit.

### 2.6 BNDA — https://bnda.gov.bd/

[Observed] Enterprise-architecture portal for government IT staff (TOGAF, e-Service Bus, standards). English only, `#` placeholder links, news stops 2024. Not a citizen service → poor fit.

## 3. International benchmarks — principles to adapt [Benchmark]

| Source | Principle worth adapting | How it applies here |
|---|---|---|
| GOV.UK | Organise by **user task, not department**; plain-language "start pages" with eligibility → what you need → steps → start; one consistent page template per service | myGov's detail page lacks eligibility/steps; directory is organised by issuing office |
| GOV.UK step-by-step navigation | Show a multi-stage journey as numbered stages with what happens at each | Fixes the save-vs-submit trap and "what happens next" gap |
| Singapore (gov.sg / LifeSG) | **Life-event bundles** (having a child, starting a business) across agencies | Gives a citizen-language entry beside sector/ministry facets |
| Australia (australia.gov.au) | Life-events + clear "who to contact" routing | Office/ownership info missing on myGov detail pages |
| Estonia | Once-only data principle, status transparency | Tracking + "what happens next" as first-class UI |
| USWDS | Tokenised, accessible component system; tested patterns for forms, step indicators, alerts | Foundation for our own Bangla-first system (adapt, don't copy the look) |

## 4. Bangladesh-specific considerations (constraints, mostly [Hypothesis] until tested)

Bangla primary, English secondary, mixed-script service names; low-cost Android phones (~360–412 px wide); intermittent/slow mobile data; wide range of digital literacy; older users; assisted use (family members, union/upazila digital centres, "সহায়ক" assistants already exist on myGov); government jargon (অনাপত্তি, প্রত্যয়ন, এপোস্টিল) that needs plain explanation.

## 5. Scoring

1–5 per criterion from the brief (weights equal; my judgement, based on the evidence above).

| Criterion | myGov | GRS | 333 | ekPay | Nagorik Sheba | BNDA |
|---|---|---|---|---|---|---|
| Room for meaningful UX improvement | 5 | 5 | 4 | 3 | 3 | 4 |
| Importance to citizens | 5 | 4 | 4 | 4 | 3 | 1 |
| Breadth of user groups | 5 | 4 | 5 | 4 | 2 | 1 |
| Complexity of service discovery to solve | 5 | 2 | 2 | 2 | 2 | 1 |
| Journeys to simplify | 5 | 4 | 3 | 3 | 2 | 1 |
| Desktop + mobile showcase potential | 5 | 4 | 3 | 3 | 3 | 2 |
| Reliable source info available | 5 | 4 | 3 | 3 | 2 | 3 |
| Homepage + inner page richness | 5 | 4 | 3 | 3 | 2 | 2 |
| **Total / 40** | **40** | **31** | **27** | **25** | **19** | **15** |

## 6. Recommendation: redesign **myGov** (runner-up: GRS)

**Why it is worth redesigning.** It is the national front door to government services and the place where "find the right service" is hardest. The competition's stated focus — card/tile layouts, simple service information, intuitive service discovery, accessibility — maps directly onto myGov's core job.

**Citizen problems it addresses.** Finding the right service among hundreds of office-centric listings; understanding eligibility and documents before starting; knowing what happens after applying; getting help or using an assistant.

**What the current experience does poorly (verified).** Office-centric facets and flat 100+ item lists; near-duplicate licence entries; detail pages missing eligibility, responsible office, steps, and post-submission expectations; save-vs-submit trap; header mixing citizen and back-office logins; blocked zoom, no `lang`, no h1, missing alt text; homepage blocked by a modal on mobile.

**What the redesign will improve (measurable targets for Phase 2).**
1. Reach a correct service in ≤3 interactions from the homepage via search *or* life-event *or* category.
2. Every service page answers, above the fold: who it's for, what you need, cost, time, how to apply (online / assisted / in person).
3. Collapse variant services (new / renew / duplicate) into one service with a clear choice.
4. Make submission state explicit (draft vs submitted) with a single unambiguous action.
5. WCAG 2.2 AA: zoom allowed, `lang="bn"`/`lang="en"`, one h1 and logical headings, labelled controls, visible focus, ≥24 px targets (aim 44 px on mobile).

**Why the inner page is a service detail page.** It is where myGov's information gaps and the submission trap live, it is reused by every service (so the improvement scales to the whole portal), and it shows content design and accessibility better than a listing page would. The specific service to feature is a Phase 2 decision; it should be high-demand and verifiable on myGov.

**Runner-up: GRS.** Strong, verifiable problems (contradictory deadlines, jargon, dead controls) and real importance, but one main job (complaints) and little service-discovery challenge, so it fits the brief's discovery and card/tile emphasis less well.

## 7. Ethics and representation

The work is an **unofficial concept redesign** for a competition. Any coded prototype must say so visibly, must not submit to or call real government systems, and must not present invented statistics, testimonials, or policies as real. Service facts used in designs must come from the live myGov pages (with the service ID noted).

## 8. Open risks

- **Figma write access:** the Figma connector is signed in (Starter plan, *View* seat). Creating editable files may need a Full/Dev seat or a personal Drafts workaround — verify before Phase 6.
- **Benchmarks** in §3 come from established public guidance and were not re-fetched this session.
- **No user testing** is possible in this timeline; personas and journeys in Phase 2 will be evidence-informed hypotheses and labelled as such.
