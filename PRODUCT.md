# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack
delegated: decide at Phase 3/4 from the requirements in the brief: excellent rendering, accessibility, performance on low-end Android, simple reliable static deployment, few dependencies. Repository: github.com/meteorboyF/UI-Design-contest (empty at start, branch `main`). The coded build supports the competition entry; the required deliverable is editable Figma designs plus a 4-page PDF.

## Users
Citizens of Bangladesh looking for, understanding, applying for and tracking government services. They span rural and urban areas, age (including older citizens), digital literacy, and disability (visual, motor, cognitive). Most read Bangla first, and many use low-cost Android phones on slow or intermittent data. Secondary users: family members and service-centre assistants (সহায়ক / উদ্যোক্তা) who apply on someone else's behalf. Typical job: "I need X from the government. Which service is it, am I eligible, what do I bring, what does it cost, how long does it take, and how do I apply or check progress?"

Evaluators: the competition's jury panel (a2i). Criteria are not published; do not invent any.

## Product Purpose
An unofficial concept redesign, for the a2i UI Design Challenge 2026, of a Bangladesh government website. The goal is to make government services easier for citizens to discover, understand and use on desktop and mobile. Success means a citizen reaches the right service quickly, understands what's needed before starting, and knows the state of their application.

**Target site: myGov (https://www.mygov.bd/).** Confirmed by the owner on 2026-12-20 after the Phase 1 comparison (docs/research/01-discovery.md). Runner-up: Grievance Redress System. Inner page: the service page for certificate attestation for students going abroad (myGov sector 67, e.g. BDGS-1723276694), with certificate-type variants collapsed into one page. Strategy: docs/strategy/02-product-strategy.md.

## Positioning
Task-first, Bangla-first service discovery for the national one-stop portal. Citizens reach a service by what they need (search, life event, category), not by which ministry issues it. Every service page answers the same citizen questions in the same order. Accessibility is built into the markup, not added later as an overlay widget.

## Operating Context
- Citizens on phones (360–412 px wide) with variable connectivity, and on shared or office desktops.
- Assisted use at digital service centres and by relatives.
- Existing myGov surfaces a redesign must still account for: service search; facets by sector, ministry/office and recipient; application status check (mobile + tracking number); citizen login and registration; separate official (দাপ্তরিক) login; help desk; tutorials; Bangla/English toggle.
- Submission flow: Figma (4 frames: 01 Homepage Desktop, 02 Homepage Mobile, 03 Inner Page Desktop, 04 Inner Page Mobile), one 4-page PDF, Figma link set to "Anyone with the link – Can view", submitted by the team leader on challenge.gov.bd by **31 Dec 2026**.

## Capabilities and Constraints
- Competition-required: desktop and mobile homepage, plus one inner page; modern card- and tile-based concepts; simple service information; accessibility for persons with disabilities; editable Figma; all text legible.
- Target WCAG 2.2 AA: zoom allowed, correct `lang`, logical headings, labelled controls, visible focus, colour never the only signal, adequate touch targets, reduced-motion support.
- Bangla and English both first-class, including mixed-script service names, Bengali conjuncts and line breaking.
- No real government integrations. Prototype interactions must be visibly marked as a concept and must never submit to or call real systems.
- Never invent statistics, testimonials, policies, seals or institutional identities. Never imply official endorsement.
- Terminology to keep, with plain-language explanations where needed: সেবা (service), আবেদন (application), ট্র্যাকিং নম্বর (tracking number), প্রয়োজনীয় কাগজপত্র (required documents), সেবার ফি (fee), সেবা প্রদানের সময়সীমা (service time), নাগরিক / দাপ্তরিক লগইন.
- Figma: file "myGov Redesign — a2i UI Challenge 2026" created and writable through the connector. The Starter plan allows 3 pages, so the four required designs are frames 01–04 on one Submission page.
- Undecided: the stack.

## Brand Commitments
None adopted yet. The redesign is a concept, not a rebrand. Using the real myGov or Government of Bangladesh marks has to be handled carefully: label the work clearly as an unofficial competition concept, and never present it as the official site. National symbolism is used with restraint (from the brief).

## Evidence on Hand
- docs/research/01-discovery.md: verified audit of myGov, GRS, 333, Nagorik Sheba, ekPay and BNDA, with the competition rules.
- Real myGov service data observed: the 7 sector names; the service list for sector 1 (111 entries); sample detail page BDGS-1689524092 (documents, free, 30 working days).
- **Absent:** user research, analytics, usage volumes and testimonials. Do not fabricate any. Personas and journeys are evidence-informed hypotheses and must be labelled as such.

## Product Principles
1. **Citizen's question first.** Organise by what the person needs to do, not by government structure.
2. **Same answers, same place.** Every service page uses one predictable structure: who, what you need, cost, time, how, then what happens next.
3. **Bangla is not a translation.** Write and typeset in Bangla first. English is equally complete, not a fallback.
4. **Honest about state.** Draft vs submitted, online vs assisted, prototype vs real: always explicit.
5. **Works on the cheapest phone on the slowest network.** Light pages, readable text, generous targets.

## Accessibility & Inclusion
WCAG 2.2 AA minimum, from the brief. Account for screen readers (including Bengali support where available), keyboard-only and switch users, low vision with zoom up to 400%, older users, low literacy, and assisted use. Do not rely on accessibility overlay widgets.
