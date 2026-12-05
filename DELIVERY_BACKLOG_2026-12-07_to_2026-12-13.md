# Graben Highlight Academy Website
## Delivery Backlog: 7–13 December 2026

| Plan detail | Value |
|---|---|
| Planned start | Monday, 7 December 2026 |
| Planned delivery | Sunday, 13 December 2026 |
| Delivery team | One developer, Prashant Gangwar (Software Engineer, SE); Project Lead BESSORA Neema Hirwa coordinates non-development work |
| Status | Proposed delivery plan; confirm at kickoff |
| Related documents | [Project Charter](./PROJECT_DOCUMENTATION.md), [Statement of Work](./STATEMENT_OF_WORK.md), [SRS](./SOFTWARE_REQUIREMENTS_SPECIFICATION.md), [Software Design](./SOFTWARE_DESIGN_DOCUMENT.md), [UI/UX Design](./UI_UX_DESIGN_DOCUMENT.md), [Developer Onboarding](./DEVELOPER_ONBOARDING.md) |

This is a time-boxed delivery backlog for the stated seven-calendar-day window. It assumes a static informational website based on the existing React/Vite project. It does not include a database, online application submission, student accounts, payment processing, or an admin portal.

The plan is achievable only if the academy supplies approved nursery/primary content, brand decisions, image permissions, and deployment access on time. Do not invent missing information or launch with unapproved facts. The signed agreement and authorized company governance remain controlling for approvals and service obligations.

## 1. Release goal

Deliver an approved, responsive, accessible, fast-loading public website for Graben Highlight Academy as a nursery and primary school, based on the existing template.

### Minimum launch scope

- Home
- About the Academy
- Early Years / Nursery
- Primary
- Admissions
- Contact
- School Life/Care only if approved content is ready
- News, dates, and gallery only if the academy supplies current approved content and media

The launch must accurately represent a nursery and primary school. Secondary-school content such as O'Level/A'Level, MPC/HGL, secondary exam outcomes, and unverified testimonials must be removed or explicitly approved as relevant.

## 2. Roles and working agreement

| Role | Owner | Responsibilities |
|---|---|---|
| Developer (DEV) | Prashant Gangwar, Software Engineer (SE) | Code, local review, technical validation, release candidate, deployment execution, technical handoff |
| Project Lead (PL) | BESSORA Neema Hirwa | Scope and schedule decisions, requirements coordination, brand/content collection, permissions, stakeholder reviews, hosting/domain coordination, acceptance recommendation |
| Academy Approver (AA) | Rwema Sadiki, Headmaster | Final approval of public facts, design/content, media, safeguarding summaries, and launch |
| Hosting/domain owner (HO) | To be confirmed | Provide authorized hosting/domain access and confirm DNS/SSL ownership |

PL may coordinate approvals but must not substitute for the academy's authorized approval where required. Keep one consolidated feedback list per review round.

## 3. Priority and estimates

- **P0 — Must:** required for a safe, usable launch.
- **P1 — Should:** include if it fits without risking P0 delivery.
- **P2 — Could:** defer if time, approved content, or access is unavailable.
- Estimates are developer effort, not elapsed time. Dependencies must be satisfied before the developer begins the dependent work.
- The developer should work one active implementation item at a time. PL tasks can run in parallel.

## 4. Backlog

### A. Project lead, academy, and operations tasks

| ID | Priority | Owner | Due | Task and completion criteria |
|---|---|---|---|---|
| PL-01 | P0 | PL + AA | Dec 7, 09:30 | **Confirm authority and decision-makers.** Confirm the assigned roles of Project Lead BESSORA Neema Hirwa and Academy Approver Rwema Sadiki (Headmaster), verify the Academy Approver's sign-off authority under the signed agreement and applicable company resolution, and identify the hosting/domain owner. |
| PL-02 | P0 | PL + AA | Dec 7, 10:00 | **Lock MVP scope.** Approve launch pages, target audience, languages, explicit exclusions, and review windows. Record decisions in one shared task/change log. |
| PL-03 | P0 | PL + AA | Dec 7, 12:00 | **Supply approved school profile.** Provide correct school name, school type, location, ages/classes, curriculum/learning approach, language(s), and approved short introduction. Each fact has an academy approver. |
| PL-04 | P0 | PL + AA | Dec 7, 15:00 | **Supply admissions and family information.** Provide approved steps, eligibility, dates, requirements, contact options, and any fees allowed for public display. Mark unavailable details “omit”; do not ask the developer to estimate them. |
| PL-05 | P0 | PL + AA | Dec 7, 15:00 | **Approve identity and design inputs.** Confirm logo, colors, typography preferences, and any existing brand restrictions. If unavailable, authorize a restrained temporary design using the current template palette, subject to later change. |
| PL-06 | P0 | PL + AA | Dec 7, 16:00 | **Provide approved media and permissions.** Supply launch images and confirm the right to publish them. Obtain required consent for identifiable children. If not confirmed, use non-identifying images or omit them. |
| PL-07 | P0 | PL + AA | Dec 8, 10:00 | **Approve child-care information.** Provide only public-approved summaries of safeguarding, health, visitor/collection arrangements, meals, transport, hours, and facilities. Omit unapproved or confidential procedures. |
| PL-08 | P0 | PL + HO | Dec 8, 12:00 | **Confirm deployment readiness.** Identify provider/account owner, domain, DNS access, hosting access, SSL method, SPA route fallback, and who will execute/approve production changes. Do not share secrets in chat or commit them. |
| PL-09 | P0 | PL | Dec 8, 12:00 | **Verify public contact channels.** Test the academy phone, email, address, map, and official social links. Remove any channel that is not confirmed. |
| PL-10 | P0 | PL + AA | Dec 10, 12:00 | **Schedule acceptance review.** Confirm reviewers and a response window for the Dec 12 release candidate; consolidate defects and approval feedback. |
| PL-11 | P0 | PL + AA | Dec 13, before launch | **Authorize launch.** Confirm content, media, scope, contact details, and acceptance checklist. Provide explicit written go/no-go. |
| PL-12 | P1 | PL + AA | Dec 10, 12:00 | **Provide optional news/gallery content.** Supply approved, dated notices and permitted images. If not received, authorize omission of those sections for launch. |

### B. Developer backlog

| ID | Priority | Estimate | Planned date | Dependencies | Task and definition of done |
|---|---|---:|---|---|---|
| DEV-01 | P0 | 2 h | Dec 7 | — | **Audit baseline and establish safe working branch.** Inspect routes, secondary-school copy, assets, data types, external requests, and local build. Record launch blockers; do not overwrite unrelated work. |
| DEV-02 | P0 | 1.5 h | Dec 7 | PL-01, PL-02 | **Translate approved scope into final sitemap and content inventory.** Route labels and content fields match the agreed MVP; unapproved sections are identified for omission. |
| DEV-03 | P0 | 4 h | Dec 8 | PL-03, PL-05 | **Refactor school data for nursery/primary content.** Remove or replace obsolete secondary-only fields and copy; use typed, reviewable content. `npm run lint` passes. |
| DEV-04 | P0 | 3 h | Dec 8–9 | DEV-02, PL-05 | **Update shared site shell and navigation.** Apply approved identity, concise caregiver-focused navigation, mobile menu behavior, page titles, and footer contact details. |
| DEV-05 | P0 | 3 h | Dec 9 | DEV-03, DEV-04, PL-03 | **Build Home and About content.** Show a concise approved introduction, obvious learning-stage and admissions links, and approved academy overview; remove unsupported metrics and claims. |
| DEV-06 | P0 | 5 h | Dec 9–10 | DEV-03, DEV-04, PL-03 | **Build Early Years and Primary pages.** Present only confirmed stages, ages, curriculum approach, and relevant family information. No invented grades, services, or policies. |
| DEV-07 | P0 | 2.5 h | Dec 10 | PL-04, PL-09 | **Adapt Admissions and Contact.** Replace secondary-school form language and choices; use verified phone/email/directions. Explain that the current inquiry action is not stored or submitted. Do not request unnecessary child data. |
| DEV-08 | P1 | 2 h | Dec 10 | PL-07 | **Add School Life/Care page or section.** Include only approved public summaries of care, facilities, and school-day information. If content is not approved, omit the section. |
| DEV-09 | P1 | 2 h | Dec 10 | PL-12 | **Include approved news/dates/gallery or omit them.** No placeholder announcements, fabricated statistics, or unapproved identifiable child images. |
| DEV-10 | P0 | 3 h | Dec 10–11 | DEV-04–DEV-09 | **Responsive and interaction pass.** Verify phone, tablet, and desktop layouts; route direct entry/refresh; keyboard menus; visible focus; empty states; and no horizontal overflow. |
| DEV-11 | P0 | 2.5 h | Dec 11–12 | DEV-10 | **Accessibility pass.** Check semantic landmarks/headings, keyboard flow, focus, contrast, labels, image alternatives, reduced-motion behavior, and zoom. Fix launch-blocking defects. |
| DEV-12 | P0 | 1.5 h | Dec 12 | DEV-05–DEV-10 | **Performance and asset pass.** Optimize approved images; defer/remove nonessential map/font/animation requests; confirm core content does not rely on third parties. Record production-build observations. |
| DEV-13 | P0 | 3 h | Dec 12 | DEV-11, DEV-12 | **Functional and release-candidate test.** Run `npm run lint` and `npm run build`; test all included routes, links, direct route refresh, images, mobile navigation, and contact actions. Log results and defects. |
| DEV-14 | P0 | 2.5 h | Dec 13 | DEV-13, PL-10 | **Resolve P0 defects and review feedback.** Fix blockers, rebuild, and return a final release candidate to PL/AA. P1/P2 work is deferred if it threatens launch. |
| DEV-15 | P0 | 1.5 h | Dec 13 | DEV-14, PL-08, PL-11 | **Deploy approved build.** Deploy using authorized access, enable/verify HTTPS and SPA fallback, and smoke-test home, included routes, assets, and contact links. Roll back if critical checks fail. |
| DEV-16 | P0 | 1.5 h | Dec 13 | DEV-15 | **Handoff and close delivery.** Provide repository/build status, deployment location, known limitations, content-update workflow, support route, and any deferred backlog. Ensure no credentials are included. |

**Estimated developer effort:** approximately 36.5 hours for P0 work, plus up to 4 hours for optional P1 items and a protected 3-hour contingency. Estimates exclude external waiting time. If actual capacity is lower, defer P1 scope before reducing quality checks.

## 5. Dated delivery plan and gates

| Date | Developer focus | Project lead focus | End-of-day gate |
|---|---|---|---|
| **Mon, Dec 7** | Baseline audit; sitemap and content inventory (about 3.5 h) | Confirm approvers, MVP, approved core facts, brand, images, and permissions | Scope and source content are usable; missing facts are explicitly omitted |
| **Tue, Dec 8** | Refactor data model; begin shared shell/navigation (about 6 h) | Approve school/care information; confirm host, domain, contacts | Static content shape and deployment route are known |
| **Wed, Dec 9** | Finish shell; build Home/About and begin learning pages (about 6 h) | Review early visual/content direction promptly | Approved academy identity is visible; no secondary claims remain on updated pages |
| **Thu, Dec 10** | Finish Early Years/Primary and Admissions/Contact (about 5.5 h); optional content only if ahead | Provide final optional content and schedule acceptance review | Feature/content freeze at end of day; missing optional content is omitted |
| **Fri, Dec 11** | Responsive and accessibility work (about 5 h) | Prepare consolidated feedback and acceptance review | Code freeze except P0 defects; release candidate is stable |
| **Sat, Dec 12** | Finish accessibility, performance, functional checks, and production preview (about 5 h) | Academy acceptance review; return one consolidated P0/P1 list | Written acceptance or explicit list of launch blockers |
| **Sun, Dec 13** | Resolve P0 feedback, authorized deployment, smoke test, and handoff (about 5.5 h) | Give written go/no-go; confirm public content and contacts | Launch only if every release gate passes; otherwise hold and communicate a revised date |

## 6. Definition of done

The release is done only when all of the following are true:

- Every P0 item is complete or formally accepted as a documented limitation by authorized approvers.
- Only academy-approved content, contact information, branding, and media are public.
- No unapproved secondary-school content or template placeholder claims remain in included routes.
- The public site is usable on mobile and desktop, and the agreed keyboard/accessibility checks pass.
- `npm run lint` and `npm run build` both succeed on the release candidate.
- Direct routes, refreshes, images, phone/email links, and HTTPS work on the production host.
- The admissions interaction accurately describes what happens to data.
- The academy approver has provided written launch approval.
- Deployment and handoff information are delivered without secrets.

## 7. Release decision and fallback

### Go criteria

Launch on Dec 13 only if:

1. Approved content and image permissions are available.
2. Hosting/domain/SSL access is ready and authorized.
3. There are no unresolved P0 defects involving incorrect content, child privacy, accessibility blockers, broken navigation, or deployment.
4. PL and the authorized academy approver provide written go-ahead.

### No-go / reduced-scope fallback

- If school facts or images are missing, omit those claims/assets; do not fabricate replacements.
- If optional content is missing, omit news, dates, gallery, or School Life rather than show empty or generic pages.
- If contact details are unverified, do not publish them as official.
- If hosting access or approval is unavailable, deliver the verified production build and handoff locally; do not deploy without authorization.
- If a backend or data-submitting form is requested, defer it to a separately scoped project.
- If P0 defects remain on Dec 13, hold launch and provide a new estimate/date rather than bypassing checks.

## 8. Risks and mitigations

| Risk | Mitigation / trigger |
|---|---|
| Approved school information arrives late | Content deadline Dec 7; omit missing content after the agreed cutoff |
| Brand assets or child-image permissions are unclear | Use approved non-identifying imagery or no image; never infer consent |
| Scope expands during implementation | PL logs change requests; only P0 launch scope proceeds inside this week |
| One developer becomes a bottleneck | PL consolidates feedback; freeze features Dec 10; defer P1/P2 work |
| Domain or hosting access is unavailable | Confirm by Dec 8; deliver a build without unauthorized deployment if blocked |
| Rebranding leaves old secondary claims in copy | Search all source content and review every included route before acceptance |
| Sunday delivery is unavailable to a required approver | Obtain acceptance and go/no-go by Saturday; otherwise move launch |
| Performance/a11y work is cut under pressure | Keep the P0 checks and reduce pages/effects rather than bypassing them |

## 9. Deferred backlog after launch

Only add these to a later, separately prioritized backlog if approved:

- CMS or academy admin interface.
- Backend/database and online inquiry submission.
- Student/family accounts or records.
- Payment collection or fee management.
- Additional languages and translation workflow.
- Advanced analytics, search, integrations, or automated content feeds.
- New features or major redesigns outside the signed project scope.
- Ongoing maintenance and support tasks covered by the service agreement.

## 10. Daily status format

Use one short update each day:

```text
Date:
Completed:
Next:
Blocked / decision needed (owner + deadline):
Scope or schedule risk:
Build/check status:
```

Keep decisions and approvals in a written project record. Do not put credentials, student information, or other sensitive material in the status log.

## 11. Approval

This backlog is a delivery plan, not a change to the signed service agreement. Confirm capacity, dates, scope, authorized approvers, and hosting responsibilities at kickoff.

| Role | Name | Approval / date |
|---|---|---|
| Project Lead | BESSORA Neema Hirwa | To be completed |
| Academy Approver / Headmaster | Rwema Sadiki | To be completed |
| Developer / Software Engineer (SE) | Prashant Gangwar | To be completed |
