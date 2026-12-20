# Phase 2 — Product strategy: myGov concept redesign

Date: 2026-12-20 · Target confirmed: **myGov (mygov.bd)** · Status: unofficial competition concept.

Evidence labels: **[Observed]** seen on the live site · **[Hypothesis]** reasoned, untested · **[Decision]** our design choice.

---

## 1. What the live directory actually contains [Observed 2026-12-20]

Service counts per sector, counted from rendered directory pages:

| Sector (as myGov names it) | Services | Who it really serves |
|---|---:|---|
| লাইসেন্স, সনদ, প্রত্যয়ন, অনাপত্তি ও অনুমতি | 343 | businesses + citizens |
| অভ্যন্তরীণ সেবা (internal) | 312 | **government staff** |
| অন্যান্য (others) | 144 | mixed |
| জেলা প্রশাসনের সেবাসমূহ | 111 | citizens + traders (mostly trade licences) |
| বিদেশগামী নাগরিকদের সার্টিফিকেট সত্যায়ন | 101 | students + migrant workers |
| ব্যাংক ও আর্থিক প্রতিষ্ঠান | 29 | mixed |
| কৃষি, মৎস্য ও প্রাণিসম্পদ সম্পর্কিত | 14 | farmers |
| **Total listings** | **1,054** | (some services appear in more than one facet) |

Other observations that shape the strategy:
- **Recipient facet:** নাগরিক/প্রতিষ্ঠান · ব্যবসায়ী · সরকারি কর্মকর্তা-কর্মচারী · শিক্ষার্থী. The citizen tab lists **702 services in one flat list**, and its first entry is a staff leave application (ছুটির জন্য আবেদন).
- **Ministry facet:** ~40 ministries/divisions, including two marked "(বিলুপ্ত)" (dissolved) that are still listed.
- **Variant explosion:** the attestation sector has a separate service per certificate type (SSC, HSC, Dakhil, Alim, the vocational variants, the diplomas…). The DC sector does the same per trade-licence commodity (new / renewal / duplicate).
- **Ministry names inside service titles** ("… (স্বরাষ্ট্র মন্ত্রণালয়)") make titles long and push the citizen's keyword away from the start.
- **Status check:** a form with mobile number + tracking number. The two inputs have visual floating labels that are **not programmatically associated** (unnamed for screen readers).
- **43% of listings** sit in "internal" or "others": the sector facet does not match how citizens think.

## 2. Users

Personas are **evidence-informed hypotheses**: built from the services myGov actually offers and its facets, not from interviews. Labelled for honesty.

### P1 — Nusrat, 19, HSC graduate in Rajshahi, applying to study abroad
- **Goal:** get her HSC certificate and transcript attested for a foreign university, fast and once.
- **Device:** mid-range Android, mobile data; may use a laptop at a cyber café.
- **Pain [Observed in content]:** has to choose among 101 attestation services by certificate type; no clear statement of which office attests; file rules (JPEG/PNG ≤1 MB) hidden in fine print; Safari issues; doesn't know if e-Apostille applies to her destination.
- **Success:** finds the service in under a minute, knows the cost (200 ৳ per page) and time (5 working days) before starting, submits correctly the first time.

### P2 — Abdul Karim, 58, small cloth trader in Jessore, renewing a trade licence
- **Goal:** renew his cloth-selling licence (কাপড় বিক্রয়ের লাইসেন্স নবায়ন).
- **Device:** basic Android, large text setting; often helped by his son or a local digital centre operator.
- **Pain [Hypothesis]:** long, near-identical titles (new / renew / duplicate); official vocabulary; worries about "saving" vs "submitting".
- **Success:** picks "renew" from one licence service, and someone helping him can follow the same clear steps.

### P3 — Rumana, 34, union digital centre entrepreneur (assisted-service operator)
- **Goal:** apply on behalf of several villagers per day, then track their applications.
- **Device:** desktop at the centre, slow broadband.
- **Pain [Hypothesis]:** has to re-find services each time; status check is a separate page; needs to explain fees and documents to people standing in front of her.
- **Success:** search → service → printable "what to bring" checklist; fast status check from the homepage.

### P4 — Mizanur, 45, low-vision user (screen magnifier + Bangla screen reader)
- **Goal:** check his application status independently.
- **Pain [Observed]:** pinch-zoom disabled; unlabelled status inputs; images without alt; no h1.
- **Success:** zooms to 200–400% with no loss; screen reader announces "মোবাইল নম্বর" and "ট্র্যাকিং নম্বর" fields and the result.

Secondary: government staff (internal services, official login). They are real users but should not crowd the citizen front door, so we give them a clear separate entry.

## 3. Key journeys

| | J1 Find & understand a service (P1) | J2 Check application status (P3, P4) | J3 Apply with help (P2 + P3) |
|---|---|---|---|
| **Goal** | Know if this is the right service and what it takes | Know where my application is | Get a service without doing it alone |
| **Entry** | Homepage search or "going abroad" life-event entry | Homepage status panel (no login) | Homepage "get help" or a service page's help block |
| **Needs** | Name in plain Bangla, who it's for, documents, fee, time, how to apply | Mobile number + tracking number (from SMS) | Nearest centre/helpline, printable checklist |
| **Confusion today** | 101 variants; office unknown; rules in fine print | Status lives on a separate page; unlabelled fields | Help desk split into 3 items; channels unexplained |
| **Actions** | Search → pick certificate type → read summary → start | Enter 2 fields → see status | Open help → choose channel |
| **Feedback** | Summary updates per certificate type and page count (cost) | Status shown in words + step position, not colour alone | Channel, hours, what to bring |
| **Done** | Starts the real application at mygov.bd **(prototype hands off; doesn't submit)** | Knows current step and next step | Knows where to go or call |
| **Errors / recovery** | No results → suggestions, browse categories, help | Wrong number format → inline message in Bangla with an example; not found → check SMS, contact help | — |

The save-vs-submit trap gets its own treatment on the service page. The steps show **"সংরক্ষণ ≠ দাখিল"** (saved is not submitted) as a stated stage. We describe the real flow; we do not redesign the application form (out of scope).

## 4. Information architecture [Decision]

Three entry routes into the same 1,000+ services, with the citizen's words first:

1. **Search** (primary). Accepts Bangla and English, suggests real service names, and tolerates partial words.
2. **Life situations ("কী করতে চান?")**. Curated groups built only from real myGov services:
   - বিদেশে পড়াশোনা বা চাকরি (attestation sector, overseas welfare services)
   - ব্যবসা ও লাইসেন্স (trade licences, permits)
   - কৃষি, মৎস্য ও প্রাণিসম্পদ
   - পরিবার ও সনদ (birth/death/marriage/succession certificate attestation, family certificates)
   - ব্যাংক ও আর্থিক সেবা
   - শিক্ষার্থী (student recipient facet)
3. **Browse all**: the existing sector / ministry / recipient facets, kept for completeness, with real counts and dissolved divisions hidden.

Government staff: "সরকারি কর্মকর্তা-কর্মচারীদের জন্য" as one clearly labelled entry (internal services + official login), not mixed into the citizen lists.

**Variant collapse [Decision]:** a service family (e.g. certificate attestation for study abroad) becomes one service page with a "which certificate?" choice. Each choice keeps its real myGov service ID, so it still hands off to the correct real form.

### Homepage purpose
In one screen, the homepage answers "What can I do here, and where do I start?". It has two primary tasks side by side: **find a service** (search) and **check an application** (status). Below those come life situations, popular services, browse-all, how applying works (including the submit step), and get help (help desk, digital centres, 333). Nothing decorative: no invented stats, slides or testimonials.

**Header:** concept mark · language toggle (বাংলা | English) · আবেদনের অবস্থা · সহায়তা · লগইন (citizen). Registration sits inside login. Official login moves to the staff entry and the footer.

## 5. Inner page: service page — certificate attestation for students going abroad

**Source:** BDGS-1723276694 (HSC) and its 10+ sibling certificate types in sector 67. Verified facts:
- Required: copy of the certificate (original/provisional) or academic transcript.
- Files: max **1 MB**, **JPEG/JPG/PNG** only; wait for upload to finish.
- e-Apostille: recognised-country list (link to the MoFA apostille directory); apostilled certificates need no further attestation or notarisation.
- Safari users: use another browser if upload fails.
- **Fee: 200 ৳ per page · Time: 5 working days.**
- Process rules: red-star fields required; save ≠ submit; tracking number by SMS after submit.

**Not stated on the page; must not be invented** (show as "to be confirmed" or omit): the deciding office's name (only implied by the MoFA link), the payment method, eligibility beyond "students going abroad", and the delivery method for the attested document.

Page structure (same order on every service page):
1. Title in plain Bangla + one-line "who this is for".
2. **At a glance:** fee, time, apply online, documents count.
3. **Choose your certificate:** SSC / HSC / Dakhil / Alim / vocational / diploma… Each maps to its real service ID.
4. **What you need:** checklist + file rules shown before upload time, not after.
5. **Cost calculator:** pages × 200 ৳. Simple arithmetic on the real fee, no invented data.
6. **Steps:** log in or register → fill the form → upload → save → **submit to the office** (emphasised) → SMS tracking number → attested.
7. **e-Apostille:** is my country covered? (links to the real list).
8. **Help:** help desk, digital centre, 333. Related services.
9. Primary action: "myGov-এ আবেদন শুরু করুন". In the prototype it is clearly marked as a concept that opens the real page or a notice; it never submits.

**Why this page:** a high-demand, nationally relevant service that myGov itself promotes with a tutorial on its homepage. It exercises variant collapse, document rules, fees, the submit trap and status, so the improvements carry to every service page.

## 6. Measurable UX targets

| # | Target | Today [Observed] | Concept |
|---|---|---|---|
| 1 | Interactions from homepage to correct attestation service | search, or sector tile → scan 101 items | ≤3 (search, or life situation → service → certificate type) |
| 2 | Service facts visible before scrolling on a 360×740 phone | title + "apply" button | who, fee, time, how to apply |
| 3 | Distinct service entries for one attestation need | 10+ (one per certificate type) | 1 page with a choice |
| 4 | Status check reachable | separate page | on the homepage, no login |
| 5 | Programmatically labelled status inputs | 0 of 2 | 2 of 2 |
| 6 | Zoom | blocked (`user-scalable=no`) | allowed to 400%, no horizontal scroll at 320 CSS px |
| 7 | Page language declared | no `lang` | `lang="bn"` / `lang="en"`, with spans for mixed text |
| 8 | Headings | no h1 on directory | one h1 per page, no skipped levels |
| 9 | Images with appropriate alt | 3 of 120 | 100% (decorative marked as such) |
| 10 | Tap targets on mobile | mostly ≥24 px | ≥44 px for primary actions, ≥24 px minimum |

Targets 1–4 need usability testing to validate. We'll label them as design targets, not results.

## 7. Deliverable mapping

| Figma frame | Content |
|---|---|
| 01 Homepage Desktop (1440) | header, search + status, life situations, popular services, browse-all, how it works, help, footer |
| 02 Homepage Mobile (360) | same priorities recomposed for one hand: search first, status second, life situations as a list |
| 03 Inner Page Desktop | attestation service page, with side summary and steps |
| 04 Inner Page Mobile | the same page with a sticky "at a glance" and the apply action within thumb reach |

Figma file: "myGov Redesign — a2i UI Challenge 2026" (Starter plan: 3 pages max → Submission page holds frames 01–04; Design system; Notes & research). Write access verified.
