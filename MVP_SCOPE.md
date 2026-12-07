
# G.S Gacuba II A Website
## MVP Scope and Requirements

| Document detail | Value |
|---|---|
| Product | Public website for a nursery school |
| Customer / school identity | **To confirm:** repository description says G.S Gacuba II A; existing project documents and app say Graben Highlight Academy |
| Status | Draft for team review |
| Version | 0.1 |
| Prepared | 7 December 2026 |
| Project Lead | BESSORA Neema Hirwa (confirm this assignment applies to this school) |
| Academy Approver | Rwema Sadiki, Headmaster (confirm this assignment applies to this school) |
| Developer | Prashant Gangwar |
| Related documents | Project Charter, Statement of Work, SRS, Software Design Document, UI/UX Design Document, and Delivery Backlog |

> **Approval gate:** Confirm the school identity and authorized approvers before publishing names, school facts, branding, imagery, or contact details. This MVP document narrows the proposed website scope; it does not amend the signed service agreement.

## 1. Purpose

Deliver a small, clear, mobile-friendly website that helps parents and caregivers learn about the school, explore Nursery 1–Nursery 3, view approved school photos, and understand how to ask about admission.

The experience should feel welcoming and suitable for a nursery—not like a secondary-school portal. Keep the existing brown/orange color family as requested, but use it in a softer, calmer way. The exact palette, logo, and school identity remain subject to school approval.

## 2. MVP in one sentence

A static informational website with **Home, About, Gallery, and Admissions** pages, plus three nursery class sections: **Nursery 1, Nursery 2, and Nursery 3**.

## 3. Users and primary tasks

The primary users are parents and caregivers, especially visitors using a phone.

They should be able to:

1. Understand what school this is and what it offers.
2. Find Nursery 1, Nursery 2, and Nursery 3 information.
3. See approved, appropriate school photographs.
4. Understand the next step for asking about admission.
5. Find verified school contact information, if the school approves it.

The website is informational. It is not a student portal or an online student-record system.

## 4. MVP pages and content

### 4.1 Home — `/`

**Purpose:** Welcome families and make the next useful action obvious.

**Required content**
- Approved school name and logo or text identity.
- One clear welcome heading and a short, school-approved introduction.
- A calm, static hero with one approved image or a simple color background.
- Clear links to About, Gallery, Admissions, and the Nursery sections.
- A simple Nursery 1 / Nursery 2 / Nursery 3 overview.
- A clear admission inquiry action.
- A footer with approved contact details and essential navigation.

**Design direction**
- Remove the current large home-page card/dashboard grid.
- Remove the rotating hero, auto-advancing slides, and secondary-school claims.
- Keep the hero uncluttered: short message, one primary action, and optionally one secondary action.
- Use warm, friendly imagery and plain language, without implying facilities or activities that have not been verified.

### 4.2 About — `/about`

**Purpose:** Introduce the school and its approved approach to early learning.

**Required content**
- Approved school overview and location.
- Approved mission, values, or learning approach, if provided.
- A short explanation of what families can expect.
- A route to the Nursery sections and Admissions.

**Do not publish** unverified founding dates, leadership biographies, accreditation, statistics, testimonials, facilities, or claims about outcomes.

### 4.3 Nursery class sections — `/nursery`

**Purpose:** Let families explore the three requested nursery levels.

Present these as three clearly labelled sections on one simple Nursery page:

- Nursery 1
- Nursery 2
- Nursery 3

Each section may include only school-approved information, such as age/class eligibility, learning focus, and practical details for families. The school must confirm the class names, ages, descriptions, and any progression information. Do not invent age ranges, curriculum details, or promises.

Use short sections and clear headings. A parent should be able to identify the relevant class and reach Admissions without navigating a complex portal.

### 4.4 Gallery — `/gallery`

**Purpose:** Show approved photographs that help families understand the school environment.

**Required behavior**
- Display approved images with useful captions or alternative text.
- Work on mobile and desktop.
- If there are no approved images ready, show a simple message or omit the gallery link until content is available; do not use placeholder photos as though they depict the school.
- Obtain the school’s approval and required consent before publishing identifiable children.
- Do not publish children’s names or sensitive personal details in captions, filenames, or alternative text.

A basic image grid is sufficient for MVP. A complex lightbox or animated gallery is not required.

### 4.5 Admissions — `/admissions`

**Purpose:** Explain how a parent or caregiver can make an admission inquiry.

**Required content**
- Approved admission steps and requirements, if supplied.
- Verified official contact option(s).
- A clear explanation of what the form does before a visitor enters information.
- A next step that does not imply the school received an inquiry when it has not.

**Form baseline**
- Keep the current frontend-only architecture unless a separate data-submission service is approved.
- If retaining a form, limit fields to approved adult/caregiver contact details, class of interest (Nursery 1, 2, or 3), and an optional general message.
- Do not request a child’s name, date of birth, health information, or other child-specific personal data in this MVP.
- State clearly that the website does **not** send or store the form. It may prepare a message for the visitor to send using their own email app, or provide a copy action.
- Do not call a locally prepared message an “application received,” “submission complete,” or equivalent.

If the school requires the form to submit directly to staff, treat that as a separate scope decision requiring a privacy, security, data-handling, and operational review.

## 5. Navigation and visual direction

Use a short, consistent navigation:

- Home
- About
- Nursery
  - Nursery 1
  - Nursery 2
  - Nursery 3
- Gallery
- Admissions

The nursery levels may appear as links within the Nursery page instead of separate routes. The navigation should work on mobile and desktop and clearly identify the current page.

**Visual direction**
- Retain the current brown/orange color family, but use softer, warmer tones and simple backgrounds.
- Make the interface feel calm, caring, and appropriate for early childhood education.
- Prefer readable text, generous spacing, simple shapes, and authentic approved imagery.
- Avoid dark, high-contrast “school portal” styling, sports/athletics branding, dense cards, oversized dashboards, and decorative effects that compete with the content.
- Do not change the school logo or make final brand decisions without approval.

## 6. Technical and quality requirements

- Continue using the existing React, TypeScript, and Vite application unless the developer identifies a specific blocker.
- Keep school content in the existing static content/data approach; no database, CMS, or backend is included.
- Remove or hide unrequested pages and navigation items from the MVP experience. Do not leave routes that display outdated secondary-school information.
- Ensure direct page entry, browser refresh, and Back/Forward navigation work for supported routes.
- Make layouts usable on phones, tablets, and desktop screens without horizontal scrolling.
- Use semantic headings and landmarks, labelled controls, visible keyboard focus, readable contrast, and appropriate image alternatives.
- Respect reduced-motion settings. The MVP hero should be static and must not require animation to reveal information.
- Optimize approved images and avoid unnecessary third-party requests.
- Use only verified school facts, approved contact details, and permitted media.
- Do not add analytics, accounts, payment features, student records, or online data storage as part of this MVP.

## 7. Explicitly out of scope

Unless separately approved and estimated, do not build:

- Primary school pages or primary grades.
- Separate Contact, News, Calendar, School Life, Sports, Campus, Outcomes, or academic-program pages.
- A CMS, admin portal, database, backend, authentication, or online data-submitting form.
- Student or parent accounts, student records, payment collection, or fee management.
- Unapproved translations, maps, social integrations, analytics, testimonials, statistics, or school claims.
- Complex carousels, animation-heavy interactions, or an elaborate photo lightbox.
- Any secondary-school content such as O’Level/A’Level, MPC/HGL, exam outcomes, or athletics claims.

## 8. Content and approval dependencies

Before the relevant content is implemented or published, the Project Lead and authorized school approver should provide or confirm:

- The correct school name and whether the existing Graben Highlight Academy identity applies.
- Authorized decision-makers and sign-off responsibilities.
- Approved logo, colors, and any brand constraints.
- Official location, phone, email, and other contact channels to publish.
- Nursery 1–3 names, age/class details, and approved descriptions.
- Admissions steps and any requirements or dates the school wishes to publish.
- Approved photographs and the required permission/consent for their use.
- The intended behavior of the admissions form: local email/copy preparation only, or a separately scoped submission service.
- Hosting, domain, HTTPS, deployment owner, and route fallback requirements.

If information or permissions are missing, omit the affected claim, field, or image. Do not fill gaps with invented content.

## 9. Backlog alignment and team handoff

The existing `DELIVERY_BACKLOG_2026-12-07_to_2026-12-13.md` is a proposed delivery plan for a broader nursery-and-primary website. This MVP scope should be treated as the agreed page direction **only after stakeholder approval**. Update the backlog before implementation so that task names and acceptance criteria match this document.

| Existing backlog item | MVP treatment |
|---|---|
| PL-02 — Lock MVP scope | Update to the pages and exclusions in this document; confirm school identity and approvers. |
| PL-03, PL-04, PL-05, PL-06, PL-09 | Keep as prerequisites, but collect information for the confirmed school and Nursery 1–3 scope. |
| PL-08, PL-10, PL-11 | Keep as deployment, review, and launch gates, subject to the signed agreement and confirmed owners. |
| PL-12 — Optional news/gallery content | Remove the news portion from MVP; keep gallery media only if approved and permitted. |
| DEV-01 — Audit baseline | Keep; record current secondary-school content, hero behavior, routes, form behavior, and unverified assets. |
| DEV-02 — Sitemap/content inventory | Replace with the sitemap and page inventory in this document. |
| DEV-03 — Refactor school data | Keep; remove secondary-school data and use only approved identity and nursery content. |
| DEV-04 — Shared shell/navigation | Keep; implement the concise MVP navigation and nursery-school tone. |
| DEV-05 — Home and About | Keep; remove the dashboard/card grid and replace secondary-school content. |
| DEV-06 — Early Years and Primary | Narrow to the Nursery 1–3 sections. **Primary is out of scope.** |
| DEV-07 — Admissions and Contact | Keep the Admissions page and approved contact actions; **do not create a separate Contact page** for this MVP. |
| DEV-08 — School Life/Care | Defer; out of scope. |
| DEV-09 — News/dates/gallery | Remove news/dates; keep Gallery only if approved media is available. |
| DEV-10 to DEV-16 | Keep responsive, accessibility, performance, test, review, deployment, and handoff work, adjusted to the smaller agreed scope. |

The backlog’s optional P1 work must not be used to reintroduce excluded pages without a scope decision. Record new requests as change requests, with impact and approval, rather than adding them informally to the MVP.

## 10. Definition of done

The MVP is ready for acceptance when:

- The school identity and authorized approval route are confirmed.
- The Home, About, Gallery, Admissions, and Nursery 1–3 experience matches the approved scope.
- No unapproved secondary-school content, template claims, or unrelated navigation remains.
- The hero is static, simple, and understandable without animation.
- The brown/orange color family is retained in an approved nursery-appropriate presentation.
- All public school information, contacts, and media are approved.
- The admissions form accurately explains whether information is sent or stored.
- Navigation, mobile layouts, keyboard operation, image alternatives, and reduced-motion behavior are reviewed.
- Direct routes and refreshes work on the agreed production host.
- `npm run lint` and `npm run build` succeed.
- The academy approver provides written acceptance and launch authorization.
- Deployment is performed only with confirmed hosting ownership and authorized access.

## 11. Change control

This document defines the proposed MVP product scope. Any request to add a page, collect or transmit personal data, add a backend/CMS, change the visual identity, or publish new school claims should be recorded and reviewed for schedule, cost, privacy, and operational impact. The authorized parties must approve material changes in writing before implementation.