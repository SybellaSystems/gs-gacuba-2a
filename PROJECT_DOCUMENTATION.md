# Graben Highlight Academy Website Project Charter

| Charter detail | Current information |
|---|---|
| Project | Graben Highlight Academy public website |
| Customer organization | Graben Highlight Academy |
| Service provider | Sybella Systems |
| Project type | Template-based website development and redesign |
| Charter status | Draft for stakeholder review |
| Version | 1.0 |
| Prepared | 5 December 2026 |
| Project Lead | BESSORA Neema Hirwa |
| Academy Approver / Headmaster | Rwema Sadiki |
| Developer / Software Engineer (SE) | Prashant Gangwar |
| Target delivery date | Confirm against the signed service agreement |

This charter defines the intended outcomes, boundaries, delivery approach, and success measures for the website project. It summarizes the supplied website service agreement and the current application state. It is not a replacement for the signed agreement.

## 1. Project overview

### Project name and purpose

The project is to prepare and deliver a clear, responsive public website for Graben Highlight Academy. The work continues from an existing website template and codebase, adapting it into a clean, accessible, fast-loading, and human-centered experience.

### Business case and opportunity

The website is an important information channel for students, families, staff, and the wider community. Continuing from an existing template provides a starting point, while a focused redesign creates an opportunity to:

- Make essential school information easier to find and understand.
- Present a consistent and trustworthy academy identity.
- Improve mobile usability, accessibility, and loading performance.
- Give the academy a maintainable foundation for approved content updates.

### Problem statement

The existing template contains extensive promotional content and interactive elements that need review and refinement for the academy. The school profile, contact details, public claims, and media also need confirmation so that the published site is accurate and appropriate for its intended audience.

### Target audience and potential users

- Prospective students looking for programs, admissions, and contact information.
- Parents and caregivers researching the school and practical enrollment details.
- Current students, families, and staff looking for announcements and school information.
- Community members and education partners learning about the academy.
- Academy staff responsible for approving and maintaining public content.

## 2. Project objectives and success measures

The project will be considered successful when:

1. The academy has approved the identity, content, images, and contact information used on the public site.
2. The agreed website pages and responsive layouts are delivered and approved.
3. Visitors can navigate the main sections and find key information on mobile and desktop.
4. The site has no known blocking accessibility issues in the agreed review of keyboard use, headings, labels, contrast, and image alternatives; WCAG 2.2 AA is the design target.
5. The production build completes successfully, all required assets load, and the deployed site works over HTTPS.
6. Loading performance is measured on representative mobile conditions and major bottlenecks are addressed before launch.
7. Academy stakeholders receive a clear handoff for content changes, maintenance, and technical support.

Performance and accessibility results should be recorded during acceptance testing. No measured results are claimed by this draft charter.

## 3. Scope

### In scope

The supplied service agreement lists these services:

- Website planning and design.
- Website development.
- Responsive layout.
- Website deployment.
- Domain and hosting configuration.
- SSL security configuration.
- Website maintenance.
- Minor content updates.
- Technical support.

The current implementation work also includes:

- Continuing from the existing React website template.
- Rebranding the interface and bundled content for Graben Highlight Academy.
- Organizing public content in the frontend so it can be reviewed and maintained.
- Improving clarity, accessibility, and performance as the design is refined.
- Providing a local development and production build workflow.

### Out of scope unless separately agreed

- Building an admin portal or content management system.
- Database, authentication, or custom API development.
- Persisting admissions inquiries or collecting personal data on a server.
- Payment processing, student records, or other sensitive-data workflows.
- Major features or integrations not described in the signed agreement.
- Claims, content, translations, or functionality that have not been approved by the academy.

Requests that materially expand scope should be documented, estimated, and approved by the parties before implementation.

## 4. Deliverables

1. **Website design and implementation** based on the existing template and the approved academy identity.
2. **Responsive public website** containing the agreed sections and approved content.
3. **Local development setup** with documented install, run, type-check, build, and preview commands.
4. **Production build** prepared for the agreed hosting environment.
5. **Deployment configuration** for the approved domain, hosting, HTTPS, and SPA route handling.
6. **Handoff documentation** describing the project, technical structure, content ownership/update process, and operational follow-ups.
7. **Maintenance and support** during the service period defined in the signed agreement.

## 5. Current technical baseline

- Frontend: React 19 and TypeScript.
- Build and development server: Vite 6.
- Styling: Tailwind CSS 4 and project CSS.
- Navigation: React Router.
- Icons and motion: Lucide React and Motion.
- Content: bundled frontend data in `src/data/schools.ts`.
- Backend: none.
- Database: none.
- Contact form: prepares an inquiry in the browser; it does not transmit or persist submissions.

The project runs locally with Node.js 20 or newer and npm:

```sh
npm install
npm run dev
```

The development server runs at `http://localhost:3000`.

```sh
npm run lint
npm run build
npm run preview
```

Key locations:

| Location | Purpose |
|---|---|
| `src/App.tsx` | Site composition and section navigation |
| `src/data/schools.ts` | Bundled academy profile and content |
| `src/types.ts` | Content type definitions |
| `src/components/` | Reusable site sections and controls |
| `assets/` | Public images and logo |
| `vite.config.ts` | Development, build, and asset configuration |
| `README.md` | Setup and common project commands |

## 6. Stakeholders and responsibilities

| Stakeholder | Responsibilities |
|---|---|
| Academy Approver — Rwema Sadiki (Headmaster) | Approve public content, design, and final academy acceptance |
| Project Lead — BESSORA Neema Hirwa | Coordinate scope, schedule, stakeholder reviews, collection of accurate text/images/school details and permissions, hosting, and acceptance recommendation |
| Sybella Systems | Plan, design, develop, deploy, and provide the agreed hosting, maintenance, updates, and technical support |
| Developer — Prashant Gangwar (Software Engineer, SE) | Maintain code quality, test changes, document technical decisions, and raise risks or scope changes |
| Website visitors | Use public information and contact the academy through the channels provided |

Rwema Sadiki (Headmaster) is the named Academy Approver. The Project Lead should consolidate feedback and coordinate any additional content owners to avoid conflicting instructions.

## 7. Schedule and milestones

The signed service agreement specifies a service period and contains handwritten project dates. Confirm the authoritative start, delivery, launch, and service-end dates with the parties before treating this schedule as approved.

| Milestone | Target / status |
|---|---|
| Confirm named roles and authorized sign-off route | Roles assigned; verify authority at kickoff |
| Confirm school facts, content, brand assets, and contact channels | To be confirmed |
| Review and approve website design/content | To be scheduled |
| Complete implementation and internal testing | To be scheduled |
| Academy acceptance review | To be scheduled |
| Configure domain, hosting, and SSL | To be scheduled; requires access |
| Launch and handoff | Target date to be confirmed against the signed agreement |
| Maintenance and support period | Refer to the signed agreement |

## 8. Assumptions, constraints, and dependencies

### Assumptions

- The existing React/Vite project is the agreed starting template.
- The public website can initially operate with static, bundled content.
- The academy will provide or approve the information and media displayed.
- Domain and hosting access will be made available by the responsible party when deployment is scheduled.

### Constraints

- The current site has no backend or database.
- The admissions inquiry form is not an online submission service.
- The project must remain maintainable and avoid unnecessary complexity and dependencies.
- Work outside the agreed service scope requires a separate written approval.

### Dependencies

- Timely access to the academy's approved logo, brand decisions, copy, and images.
- Confirmation of accurate contact details, social links, location, programs, and public claims.
- Hosting and domain credentials or coordination with the domain/hosting owner.
- Timely review and acceptance from the academy approver.

## 9. Risks and responses

| Risk | Response |
|---|---|
| Incorrect or unapproved school details are published | Require academy review and approval; flag uncertain facts rather than inventing them |
| Placeholder testimonials, statistics, or imagery appear factual | Verify evidence and permissions, or remove the content before launch |
| Visitors expect the inquiry form to submit online | State clearly that the form prepares an email/copy only; decide explicitly before adding a submission service |
| Late content or stakeholder feedback affects delivery | Assign a primary approver and agree review dates |
| Large media, external fonts, maps, or motion slow the site | Measure real loading behavior; optimize, defer, or remove nonessential assets and requests |
| Hosting or domain access is unavailable | Confirm ownership and access before the launch milestone |
| New requests expand the agreed scope | Record the change, impact, estimate, and written approval before proceeding |

## 10. Accessibility, performance, and content principles

### Accessibility

WCAG 2.2 AA is the target for new work. The team should:

- Use semantic landmarks and a clear heading hierarchy.
- Ensure keyboard access, visible focus, descriptive control names, and adequate touch targets.
- Maintain readable contrast and never communicate meaning through color alone.
- Add useful alternative text to meaningful images; mark decorative images appropriately.
- Label form controls and expose validation and status messages to assistive technology.
- Respect reduced-motion preferences and test narrow viewports and browser zoom.
- Test key journeys by keyboard and, where available, with a screen reader.

### Performance

- Keep dependencies and client-side work lean.
- Resize and compress images; use modern formats where practical.
- Lazy-load below-the-fold media and embeds.
- Review external font and map requests; retain them only where they benefit visitors.
- Avoid unnecessary animation, large effects, and duplicate assets.
- Measure the production site on representative mobile devices and constrained connections, then prioritize the largest user-visible bottlenecks.

### Human-centered content

- Use direct, welcoming language and explain unfamiliar education acronyms.
- Prioritize practical visitor questions: what the academy offers, how to apply, where it is, and how to get help.
- Publish only verified facts and clearly distinguish announcements from evergreen content.
- Obtain appropriate permission before publishing identifiable student images or personal information.

## 11. Privacy, security, and operations

- Do not collect or persist personal data without a defined purpose, owner, retention policy, and privacy notice.
- Do not commit credentials, private keys, or service tokens.
- Use HTTPS for the deployed site.
- Configure the hosting provider to serve the application entry point for supported routes and test direct navigation and refreshes.
- Validate the production build, links, asset paths, accessibility, and mobile layouts before launch.
- Any future backend or database integration requires explicit data-flow, access-control, validation, and privacy decisions.

The agreement's scope includes deployment, domain/hosting configuration, SSL, maintenance, minor content updates, and technical support. Confirm operational owners, access, service dates, and support arrangements with the project parties.

## 12. Acceptance and change control

Before launch, the academy approver should confirm that:

- The school name, identity, contact channels, location, and public facts are correct.
- Agreed pages and responsive layouts are present.
- Primary navigation and visitor tasks work on mobile and desktop.
- The contact-form behavior is understood and accurately described.
- The site builds successfully and has passed agreed functional, accessibility, and performance checks.
- Domain, hosting, HTTPS, and route handling are configured and verified.

Any change to scope, schedule, or deliverables should be recorded with its impact and approved by both parties before work begins.

## 13. Handoff checklist

- [ ] Confirm the authorized sign-off route for BESSORA Neema Hirwa (Project Lead) and Rwema Sadiki (Academy Approver).
- [ ] Confirm dates against the signed agreement.
- [ ] Approve the academy logo, colors, contact details, social accounts, and location.
- [ ] Verify programs, admissions information, accreditation, outcomes, and announcements.
- [ ] Confirm image rights and consent for identifiable students.
- [ ] Decide whether admissions remains email/copy-only or gains an approved submission service.
- [ ] Confirm domain, hosting, SSL, access, and deployment responsibilities.
- [ ] Review accessibility and performance on representative devices and connections.
- [ ] Agree the content-update, maintenance, support, and release process.

## 14. Approval

This draft is ready for review. Completing the approval details below confirms agreement on project goals, scope, responsibilities, and acceptance approach; it does not amend the signed service agreement.

| Role | Name | Approval / date |
|---|---|---|
| Project Lead | BESSORA Neema Hirwa | To be completed |
| Academy Approver / Headmaster | Rwema Sadiki | To be completed |
| Sybella Systems representative | To be completed | To be completed |
