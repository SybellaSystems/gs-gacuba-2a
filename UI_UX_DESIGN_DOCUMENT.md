# Graben Highlight Academy
## User Interface and User Experience Design Document

| Document control | Value |
|---|---|
| Product | Public website for a nursery and primary school |
| Customer | Graben Highlight Academy |
| Status | Draft design guidance |
| Version | 0.1 |
| Prepared | 5 December 2026 |
| Project Lead | BESSORA Neema Hirwa |
| Academy Approver | Rwema Sadiki, Headmaster |
| Developer / Software Engineer (SE) | Prashant Gangwar |
| Related documents | [Project Charter](./PROJECT_DOCUMENTATION.md), [Statement of Work](./STATEMENT_OF_WORK.md), [Software Requirements Specification](./SOFTWARE_REQUIREMENTS_SPECIFICATION.md), [Software Design Description](./SOFTWARE_DESIGN_DOCUMENT.md) |

This document defines the proposed experience and interface guidance for the nursery and primary-school website. It describes intended design behavior; it does not claim that the current site already meets these guidelines. Academy branding, school information, and content must be approved before release.

## 1. Design purpose

Create a calm, welcoming, accessible website that helps parents and caregivers quickly make informed decisions about the academy. Keep the experience human and useful rather than treating the site as an advertising campaign or student-management system.

The primary user is an adult on a phone, often with limited time or a constrained connection. The design should make the next useful action clear without requiring visitors to understand school acronyms or navigate a crowded interface.

## 2. UX principles

1. **Lead with family needs:** make learning stages, admissions, school care, location, and contact easy to find.
2. **Be clear before being decorative:** use concise headings and plain language; visual effects are secondary.
3. **Use approved, real information:** never fill a layout with invented statistics, testimonials, policies, or school claims.
4. **Build trust:** explain contact-form behavior honestly, keep school details current, and identify the academy clearly.
5. **Protect children:** design for parents and caregivers; do not make children create accounts or share personal details.
6. **Design mobile-first:** support common phones and touch interaction before adding desktop enhancements.
7. **Make every interaction accessible:** keyboard access, visible focus, meaningful labels, readable contrast, and reduced motion are expected.
8. **Respect the visitor's time and data:** minimize page weight, external requests, unnecessary steps, and data collection.

## 3. Users, needs, and priority tasks

| User | Top questions/tasks |
|---|---|
| Prospective parent or caregiver | What age/class stages are available? How does learning work? How do I apply or arrange a visit? |
| Current parent or caregiver | Are there current notices or dates? How can I reach the school? |
| Prospective learner | What will the school environment and day feel like? |
| Academy staff | Is public information correct, approved, and easy to maintain? |

The site should prioritize adult decision-making. Any information intended for children should be age-appropriate and should not solicit personal data.

### Critical journeys

#### Journey A: Explore a learning stage

1. Visitor lands on Home.
2. Visitor selects **Early Years** or **Primary**.
3. Visitor reviews the confirmed age/class range, learning approach, and relevant family information.
4. Visitor selects **Admissions** or a verified contact action.

#### Journey B: Ask about admission

1. Visitor selects **Admissions**.
2. Visitor reviews approved steps, dates, eligibility, and required items, if available.
3. Visitor uses the academy's verified phone or email link.
4. If a local inquiry preparation form is present, its non-submission behavior is explained before use; it never claims the school received the inquiry.

#### Journey C: Find a school update

1. Visitor selects **News & Dates** from the home page or secondary navigation.
2. Visitor sees current approved announcements with dates and expiry/review information.
3. Expired or unapproved items are not shown as current.

## 4. Information architecture

### Proposed primary navigation

Keep the primary navigation concise. The academy should confirm final labels and whether “Early Years” is the right term.

- **Home** — accessible through the academy logo and a clear Home link.
- **About**
- **Early Years**
- **Primary**
- **Admissions**
- **School Life**
- **Contact**

News, calendar, and gallery can appear as secondary links from Home, School Life, or the footer when there is approved content. Do not add empty or duplicate navigation items to fill space.

### Sitemap

```text
Home
├── About the Academy
├── Early Years / Nursery
├── Primary
├── Admissions
├── School Life & Care
│   ├── Wellbeing and safeguarding summary (approved public information)
│   ├── Facilities and activities (if confirmed)
│   └── News and dates (if maintained)
├── Gallery (optional; approved media only)
└── Contact
```

### Navigation behavior

- On small screens, provide a clearly named menu button with expanded/collapsed state and keyboard operation.
- Close the mobile menu after a visitor chooses a route; keep focus behavior predictable.
- Indicate the current page with more than color alone.
- Keep the logo link accessible by a descriptive name, such as “Graben Highlight Academy home.”
- Keep the phone/email action available in the header or a prominent contact area without overcrowding the mobile header.
- Ensure direct links, browser Back/Forward, and page refresh work on each route.

## 5. Page-level experience

### 5.1 Home

Recommended content order:

1. **Header:** approved logo/name, primary navigation, and a concise contact action.
2. **Welcome section:** one clear heading, a short verified description, an approved image or simple visual, and links to learning stages and admissions.
3. **Learning-stage choices:** two clear cards/links for Early Years and Primary, with a short approved description.
4. **Admissions summary:** the next practical action and a link to the full admissions information.
5. **School life/care:** a short introduction to approved wellbeing, facilities, or daily-life information.
6. **Current notices:** only if the academy maintains approved, current updates.
7. **Contact and footer:** verified location and channels, secondary links, and legal/privacy information where required.

Avoid a complex auto-rotating hero, oversized multi-card dashboard, repeated calls to action, and unsupported metrics. Important information must be visible without waiting for animation.

#### Home wireframe concept (mobile)

```text
[Academy logo]                [Menu]

Welcome to Graben Highlight Academy
One short, approved introduction.
[Explore learning] [Admissions]

Choose a learning stage
[Early Years / Nursery]
[Primary]

Admissions at a glance
Short approved next step.
[Admissions information]

School life and care
Approved, useful summary.

Latest notice (only when current)

Contact the academy
[Call] [Email] [Directions]
Footer links and required notices
```

### 5.2 Early Years and Primary pages

Each stage page should answer:

- Who is this stage for? Use approved age ranges and class names only.
- What does learning involve? Explain curriculum and approach in language parents understand.
- What practical information do families need? Include only confirmed hours, meals, transport, uniform, support, or facilities.
- What should a parent do next? Provide one visible admissions or contact action.

Do not mix nursery and primary information into one dense block if families need to make separate decisions.

### 5.3 Admissions

- Present steps in order, preferably as a short numbered list.
- Distinguish required and optional items.
- Display dates and fees only when confirmed, with a visible last-reviewed date if they can change.
- Explain the best contact route and expected next step.
- Do not imply that an email draft or copied message has been received.
- Avoid asking for child-specific personal or health details in the static site.

### 5.4 School Life and Care

- Use factual, reassuring language without making absolute safety promises.
- Publish only the public safeguarding/wellbeing information approved by academy leadership.
- Do not expose confidential procedures, children's schedules, or details that could compromise safety.
- Use imagery and descriptions appropriate for a nursery and primary school.

### 5.5 News, dates, and gallery

- Place the newest relevant item first; show a clear publication date.
- Remove expired notices or label archived information clearly.
- Provide a useful empty state such as “There are no current notices.”
- Publish identifiable children only with the academy's documented approval and consent process.
- Captions and alternative text should describe the image's purpose without exposing private details.
- Do not use a gallery as the only source of information about facilities or programs.

### 5.6 Contact

- Present phone, email, and address as clearly labeled text and functional links.
- If an external map is used, provide the address and a direct directions link as a fallback.
- Lazy-load optional maps; the contact page must remain usable if an embed is blocked.
- Clearly state whether an inquiry form sends data. Current behavior is local-only and does not submit or store details.

## 6. Visual design system

### 6.1 Brand inputs

Before final visual design, the academy should approve:

- Logo and permitted variants.
- Primary and secondary colors.
- Typography and language/script support.
- Photography style and image permissions.
- Any existing brand, uniform, or signage guidance.

The current brown/orange palette and current logo are inherited from the template and should not be treated as final without approval.

### 6.2 Design tokens

Use a small, reusable set of CSS variables or Tailwind theme tokens for:

- Brand colors and semantic states (text, background, border, success, warning, error).
- Body, heading, and small-print typography.
- Spacing, content widths, radii, and elevation.
- Focus ring and interactive states.

Color choices must pass contrast checks. Do not encode interaction state only through a brand color.

### 6.3 Typography and readability

- Use a small type scale with clear distinction between page title, section heading, body, and supporting text.
- Prefer body text large enough for comfortable mobile reading; avoid the tiny text used in portions of the current template.
- Use sentence case for headings and controls; reserve all-caps for limited, nonessential labels.
- Keep paragraphs short and line lengths comfortable.
- Prefer a system font stack or a small self-hosted font set when brand requirements allow; avoid loading several external font families.

### 6.4 Imagery and iconography

- Use authentic, approved photography; avoid generic stock images that imply facilities or activities the school does not have.
- Crop images responsively without cutting off important subjects or context.
- Avoid background images behind essential text unless contrast remains sufficient.
- Use icons only as support for text, never as the only label for an important action.

## 7. Responsive behavior

### Mobile

- Single-column content flow with clear section separation.
- Touch targets should be comfortably sized and spaced.
- Collapse navigation into a labeled menu.
- Keep primary actions visible without requiring horizontal scrolling.
- Prevent tables, long addresses, and buttons from overflowing.

### Tablet and desktop

- Use wider content layouts where they improve scanning, not simply to fill space.
- Keep line lengths and text sizes readable.
- Avoid dense multi-column layouts for admissions steps, policies, and important instructions.
- Preserve the same content order and meaning as mobile.

### Zoom and orientation

- Content should reflow at narrow widths and remain operable at 200% zoom.
- Avoid horizontal scrolling for ordinary text and forms.
- Support portrait and landscape use without hiding navigation or primary actions.

## 8. Interaction and accessibility patterns

- Use anchors for navigation and buttons for actions.
- Provide visible focus states with sufficient contrast.
- Ensure every menu, dropdown, modal, carousel control, and gallery control works by keyboard.
- Use clear accessible names and programmatic labels; expose expanded/collapsed and selected state to assistive technology.
- Respect reduced-motion settings. Avoid autoplay; if a carousel is retained, provide a pause control and announce changes without interrupting reading.
- Maintain logical focus order and return focus when dialogs close.
- Avoid hover-only disclosure and avoid time-limited interactions.
- Use clear form instructions and accessible error/success feedback; never use color alone to communicate status.
- Test with keyboard-only navigation, a screen reader where available, and browser zoom.

Target WCAG 2.2 AA in accordance with the SRS. Automated accessibility scans are useful but do not replace manual review.

## 9. Content design and voice

- Write for parents and caregivers first; explain education terms and avoid unexplained acronyms.
- Use short, direct sentences and concrete next steps.
- Prefer warm, respectful language over exaggerated claims and generic slogans.
- Explain what a child and family can expect without promising outcomes or safety guarantees.
- Identify the source/approver for claims about curriculum, results, facilities, fees, staffing, and policies.
- Keep time-sensitive content dated and remove or review it when it expires.
- Confirm each language version with a competent reviewer; do not publish machine-generated translations as final without review.

## 10. Privacy and child-centered design

- The public site is designed for adults; do not add child accounts, profiles, or direct messaging.
- Collect no child personal data in the static-first design.
- Minimize parent/caregiver form fields if a separate submission system is ever approved.
- Do not display student names, individual achievements, class rosters, attendance, health information, or location routines without specific approval and a documented lawful basis.
- Obtain appropriate consent for identifiable images and provide a process for removal.
- Do not expose sensitive details in image filenames, alt text, page URLs, analytics, or embedded third-party requests.
- Make external map, analytics, video, and social content optional and assess privacy before embedding.

## 11. Performance and perceived speed

- Show useful text and navigation quickly; do not block content behind animation or third-party scripts.
- Use optimized responsive images and defer below-the-fold media.
- Avoid unnecessary auto-playing media and visual effects.
- Keep external font, map, and social requests to a minimum.
- Use clear loading/empty states where content is delayed; do not show fake progress.
- Validate the Core Web Vitals targets and mobile measurement approach defined in the SRS.

## 12. Usability evaluation and acceptance

### Proposed evaluation

Before launch, ask a small group of representative parents/caregivers to complete these tasks on a phone:

1. Find the nursery or early-years age/class information.
2. Find the primary class information.
3. Explain the next step for asking about admission.
4. Find the academy's verified address and contact information.
5. Locate the latest current school notice, if that feature is included.

Record whether each participant completes the task, where they hesitate, and what wording or navigation caused difficulty. Treat findings as design input, not as evidence of broad statistical usability.

### Release acceptance checks

- Academy-approved brand and school information are used.
- Primary tasks are discoverable from the home page and usable at mobile and desktop sizes.
- Navigation labels match their destination and route refreshes work.
- Phone, email, and directions links are verified.
- The admissions interaction accurately describes what happens to supplied information.
- Keyboard, focus, contrast, labels, image alternatives, reduced motion, and zoom are reviewed.
- Images have approval/consent and are appropriately optimized.
- No placeholder claims or secondary-school remnants remain unless specifically approved.
- Performance is checked against the SRS goals on a production-like build.

## 13. Open design decisions

- Final approved visual identity, brand colors, logo, and language(s).
- Final page labels and whether Early Years and Primary are separate pages.
- Which nursery/primary details and care policies are approved for public viewing.
- Whether news, calendar, gallery, or map are needed at launch.
- Whether to retain any carousel or remove it in favor of a static hero.
- Which fonts and image formats are acceptable for brand and performance.
- The academy's child-image consent, review, and removal process.
- Whether any delegated or alternate approver is required for UI, content, or final acceptance under the project governance documents.

## 14. Revision history

| Version | Date | Change |
|---|---|---|
| 0.1 | 5 December 2026 | Initial UI/UX guidance aligned with the nursery/primary SRS and software design draft |
