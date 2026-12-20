# Product Requirements Document: Personal Engineering Portfolio

**Document ID:** PORTFOLIO-PRD-001  
**Version:** 1.1  
**Status:** Ready for discovery and implementation planning  
**Date:** 2026-12-20 (workflow revision; original 2026-11-23)  
**Product owner:** Radith  
**Primary implementer:** GPT Astra 6.3 as primary orchestrator in Orca; optional general-purpose executors  
**Language:** Engineering documents may use English; all owner-facing agent responses must be in natural Indonesian from the first reply. Site localization remains an open product decision.

> **Design independence:** This PRD deliberately does not prescribe colors, fonts, visual style, component geometry, animation language, or a layout template. The primary agent owns design discovery and may delegate it when useful. Previous mockups are context, not a binding design specification. Do not replicate them by default.

## 1. Executive summary

Build a polished, credible, content-driven personal portfolio for an AI Engineer and software builder. The site must communicate professional identity, demonstrate technical competence through verifiable project case studies, make experience and writing discoverable, and convert relevant visitors into meaningful contact. A contextual floating AI assistant should help visitors navigate the portfolio and ask questions grounded in published site content. The site must remain fully useful if the assistant is disabled.

The outcome is a **working, maintainable, deployable portfolio**, not a static concept or a collection of impressive-looking but nonfunctional UI components.

## 2. Problem and opportunity

A conventional portfolio often lists tools and screenshots without explaining decisions, ownership, constraints, outcomes, or impact. Recruiters need a fast overview; technical reviewers need depth; collaborators need an easy way to make contact. A portfolio assistant can improve discovery, but only if answers are factual, traceable, cost-controlled, and optional.

The current redesign direction has not yet met the owner's design expectations. Treat visual direction as an open research and design problem. Prior prototypes are not approved as final design.

## 3. Goals, non-goals, and product principles

### Goals

- Communicate role, specialties, and professional value within the first viewport and first 30 seconds of exploration.
- Provide an accessible path from overview to detailed, evidence-backed project case studies.
- Present professional experience, technical expertise, research, and selected writing coherently.
- Make it easy to contact the owner through a dependable contact experience and external professional profiles.
- Offer a floating assistant that answers questions about public portfolio content with clear references.
- Achieve strong usability, responsive behavior, SEO, accessibility, security, and sustainable operations.
- Support straightforward content updates without code-heavy changes for every project or article.

### Non-goals for MVP

- A general-purpose autonomous agent or chatbot that performs arbitrary internet research.
- A full CMS/admin dashboard unless content editing requirements justify it.
- User accounts, social network features, comments, payments, or newsletter infrastructure.
- Complex analytics dashboards, gamification, 3D scenes, or decorative animations as a primary goal.
- Automatically exposing private repositories, confidential employer information, or unpublished work.
- Making claims about performance, employment outcomes, or project impact without owner-supplied evidence.

### Product principles

1. **Evidence over claims:** real projects, decisions, and outcomes matter more than technology badges.
2. **Fast path and deep path:** recruiters skim; engineers drill down.
3. **Content-first design:** visual expression serves information and usability.
4. **Assistant as enhancement:** no core journey depends on AI availability.
5. **Progressive complexity:** prefer simple, replaceable architecture before adding infrastructure.
6. **Trust by default:** no fabricated content, broken calls to action, or misleading demo states.

## 4. Audiences and key jobs

| Audience | Primary question | Required path |
|---|---|---|
| Recruiter / hiring manager | Who is this person, what has he built, and how do I contact him? | Home → Experience / Resume → Contact |
| Engineer / technical interviewer | How were the systems designed, implemented, and evaluated? | Projects → Case study → Architecture / code / references |
| Potential collaborator | What areas does he work in and can we collaborate? | About / Projects / Notes → Contact |
| Researcher / open-source visitor | What experiments or artifacts are available? | Research project → Methodology / results → Public links |

## 5. Scope and information architecture

**Required routes for MVP:**

| Route | Purpose | Minimum content |
|---|---|---|
| `/` | Concise introduction and discovery | Identity, value proposition, selected projects, experience preview, contact action |
| `/about` | Human and professional context | Biography, focus areas, skills presented with evidence, values/interests as supplied |
| `/experience` | Career history | Roles, organizations, date ranges, responsibilities, selected outcomes; verified only |
| `/projects` | Browse work | Project list, categories/tags, useful filtering, descriptive previews |
| `/projects/[slug]` | Demonstrate engineering thinking | Problem, role, constraints, architecture, implementation, decisions, outcomes, lessons, relevant links |
| `/notes` | Technical writing index | Published posts or a meaningful empty state if none are ready |
| `/notes/[slug]` | Read an article | Title, date, content, headings, references, related reading when available |
| `/contact` | Initiate a conversation | Verified contact methods, working contact flow, response expectation only if owner confirms |
| `/404` | Recovery | Clear error and navigation back to content |

**Site-wide:** accessible navigation, footer, responsive behavior, metadata, theme control only if justified by design, and floating AI assistant.

**Scope decision:** `/experience` may be integrated into `/about` if user testing demonstrates a better journey, provided all required experience content remains accessible and directly linkable. Document route changes before implementation.

## 6. Functional requirements

### FR-01: Global navigation (P0)
- Consistent navigation to key sections and a prominent contact route.
- Visible current-page state; keyboard accessible; functional mobile navigation.
- Internal links must lead to actual routes or meaningful anchored sections.
- Browser back/forward and direct route loading must work.

**Acceptance:** A visitor can reach any core page from any other in no more than three deliberate navigation actions.

### FR-02: Home page (P0)
- Immediately identify the owner and his AI/software engineering focus.
- Feature a small set of **real, approved** projects, not fabricated examples.
- Provide clear routes to project detail, experience, and contact.
- Explain the owner's work in plain language; avoid unsupported superlatives.

**Acceptance:** A first-time visitor can find role, representative work, and contact path without using the assistant.

### FR-03: About and experience (P0)
- Represent biography, education, work history, specialties, and selected contributions accurately.
- Show dates, titles, and organizations only after owner verification.
- Include resume download only if a current, approved resume file exists.
- Respect confidentiality of employer/client systems and internal projects.

**Acceptance:** Every professional claim can be traced to owner-approved content; missing facts are flagged rather than invented.

### FR-04: Projects index (P0)
- Display project title, short problem/solution summary, role, domain, and available links.
- Allow filtering by meaningful tags or project type when enough content exists to justify it.
- Handle zero results, missing images, unavailable repositories, and private work gracefully.
- Do not imply all work is open source.

**Acceptance:** Filters update results correctly and can be reset; each published project links to a working detail page.

### FR-05: Project case studies (P0)
Each published project must support the following structured fields:
- Title, short summary, status and visibility classification.
- Context/problem and target users.
- Owner's actual role and scope of contribution.
- Requirements, constraints, and key trade-offs.
- Architecture and relevant implementation details.
- Validation/testing methodology and results **only where verified**.
- Lessons learned, limitations, and next steps when applicable.
- Screenshots, diagrams, repository/demo/publication links when approved and available.

**Acceptance:** At least two owner-approved case studies are fully usable before public launch, or launch is explicitly approved with fewer. No fabricated screenshots or metrics.

### FR-06: Notes and articles (P1; route scaffold P0)
- Support Markdown/MDX or equivalent structured article authoring.
- Provide accessible headings, code formatting, metadata, and canonical URLs.
- Avoid publishing placeholder articles merely to fill the index.

**Acceptance:** One complete test article renders correctly with working deep links; only owner-approved articles are public.

### FR-07: Floating portfolio assistant (P0, controlled MVP)
- Persistent but unobtrusive launcher on relevant pages; user chooses when to open it.
- Mobile-friendly panel/sheet with close, focus management, and keyboard support.
- Suggested prompts related to portfolio, experience, research, and projects.
- Answers grounded **only in approved public portfolio knowledge**, ideally with links to supporting pages.
- Explicitly acknowledge when an answer is unavailable or uncertain; do not invent details.
- Show loading, streaming or pending, empty, error, retry, and unavailable states.
- Respect current-page context where practical, without leaking hidden data.
- Rate limit requests and enforce input/output limits and cost ceilings.
- Do not allow arbitrary code execution, email sending, calendar booking, or privileged tools.
- Provide a clear privacy notice describing data handling and any third-party model use.

**Acceptance:** Evaluation set covers at least 20 representative questions, including unsupported and adversarial prompts. The assistant answers grounded questions correctly, links relevant public sources, declines unsupported claims, and remains optional. Define the pass threshold during evaluation planning; do not claim success without test results.

**Implementation note:** A structured content lookup or simple search may be sufficient initially. Add embeddings/vector database only when demonstrated retrieval quality or content volume requires it. Prefer a swappable model-provider interface.

### FR-08: Contact and external integrations (P0)
- Present owner-approved email and professional profile links (e.g., GitHub, LinkedIn).
- Provide a usable contact form **only if** there is a configured, verified delivery mechanism; otherwise use a clear mailto or direct-contact alternative.
- For a form: validate fields, prevent spam/abuse, show submission progress, handle errors, and display success only after delivery provider acknowledgement.
- Do not expose API keys or personal contact details beyond what the owner approves.
- Optional calendar scheduling is P1 and requires a verified booking destination.

**Acceptance:** End-to-end delivery test reaches the configured destination; failures do not show false success.

### FR-09: Content management (P0)
- Store portfolio content in a documented, typed, maintainable structure.
- Support drafts and publication state, stable slugs, metadata, and optional media.
- Separate content from components; enable future migration to a CMS without rebuilding the site.
- Require approval before publishing claims or project artifacts.

**Acceptance:** A developer can add a project or article by following a documented procedure without editing multiple unrelated UI components.

### FR-10: Search and discoverability (P1)
- Search across projects and notes only if content volume warrants it.
- Provide shareable deep links, related content, and useful filtering.

## 7. Content and data requirements

**Initial factual context for owner verification (not automatic publication):**
- Professional focus: AI Engineering, generative AI, AI agents, automation, and software integration.
- Experience context: AI Engineer; employer, responsibility details and dates require owner verification before publication.
- Research candidate: comparative retrieval approaches for multi-hop question answering; dataset, results and publication status require verification before public use.
- Other portfolio candidates: personal open-source projects and AI-enabled software; publish only with approved descriptions and links.

**Owner-supplied material checklist:** preferred public name, biography, current role wording, resume, profile links, contact address, professional photo (optional), approved project descriptions, screenshots/demos, project outcomes, article drafts, and privacy preferences.

**Content provenance:** Maintain a source-of-truth content inventory with `approved`, `draft`, `private`, or `needs-verification` status. The assistant's knowledge source must exclude private and unapproved entries.

## 8. UX and design autonomy

The primary agent is empowered to explore and recommend a distinctive visual identity **without a predetermined design style**. Prior reference images and prototypes can be reviewed as inspiration, but must not be treated as binding instructions.

**Design tooling:** Use Orca Artifacts for interactive HTML/CSS/JS prototypes, comparison and review. Do not use or configure MCP integrations to external design platforms, or require external design-platform files. Existing prototypes are historical references only. If Orca Artifacts is unavailable, report that limitation and ask before changing the review workflow.

Required design process:
1. Audit the current prototype and identify usability/content problems independently of aesthetics.
2. Research relevant engineering portfolios and document why patterns work or fail.
3. Produce at least **three materially different design directions**, each with a rationale, risks, and representative home/project-detail/contact views.
4. Recommend one direction using audience fit, clarity, credibility, responsiveness, and maintainability.
5. Obtain owner approval at the **design direction gate** before committing to a full visual system.
6. Create reusable design tokens/components, responsive specifications, and interaction states.
7. Validate desktop and mobile behavior with actual rendered screens, not just static design files.

**Do not prescribe:** palette, typography, card shape, visual effects, grid system, hero arrangement, theme, or motion style in advance.

**Do require:** legibility, meaningful hierarchy, clear CTAs, responsive composition, accessible controls, honest content, restrained performance impact, and a coherent design system.

**Design gate deliverables:** visual exploration, comparative rationale, selected direction, homepage + project detail + contact mockups, responsive variants, interaction inventory, and owner approval record.

## 9. Non-functional requirements

### Accessibility (P0)
- Target WCAG 2.2 AA for applicable interface behavior.
- Keyboard-operable menus, filters, form controls, and assistant; visible focus indicators.
- Semantic landmarks, meaningful labels, sufficient contrast, logical reading order.
- Reduced-motion preference respected; avoid motion-dependent navigation.

### Performance (P0)
- Target good Core Web Vitals at the 75th percentile: LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1.
- Optimize images/fonts and minimize client JavaScript; lazy-load assistant logic when appropriate.
- Do not block portfolio content on AI initialization or third-party APIs.

### SEO and sharing (P0)
- Indexable content pages, meaningful titles/descriptions, sitemap, robots rules, canonical URLs, and Open Graph metadata.
- Structured data only when accurate and appropriate.
- Draft/private content must not be indexed.

### Security and privacy (P0)
- Server-side secrets, request validation, safe Markdown/MDX rendering, appropriate security headers, dependency hygiene.
- Protect contact endpoints from abuse; sanitize/validate inputs and limit payload sizes.
- Treat retrieved content and visitor prompts as untrusted; defend against prompt injection and sensitive-data disclosure.
- Document AI retention, logging, and privacy implications; collect only necessary telemetry.

### Reliability and maintainability (P0)
- Meaningful error/empty states and graceful degradation when AI or contact services fail.
- Type checking, linting, tests, reproducible builds, documented configuration and deployment.
- Prefer modular, testable components; avoid premature microservices or infrastructure complexity.

## 10. Architecture constraints and decisions

No framework or hosting provider is mandated by this PRD. The primary agent must propose a pragmatic stack and document the decision based on SEO, rendering, content authoring, AI integration, deployment, cost, and operational burden.

**Expected logical boundaries:**
- Public site renderer and reusable UI components.
- Structured, versioned public content source.
- Contact integration with secure server-side handling when applicable.
- Optional AI API boundary with knowledge retrieval, provider adapter, guardrails, and telemetry.
- CI/CD pipeline with checks and a repeatable deployment process.

**Required architecture artifacts:** architecture decision records (ADRs), component diagram, data/content schema, API contracts if applicable, threat model, estimated recurring costs, and rollback plan.

**Cost discipline:** Choose free/low-cost services where viable, estimate AI request cost and monthly usage scenarios, set caps/alerts, and provide a non-AI fallback. Never assume a personal subscription can be used as an API credential or that subscription limits equal API quotas.

## 11. Delivery plan and approval gates

| Phase | Scope | Exit gate |
|---|---|---|
| 0. Discovery | Audit, content inventory, user journeys, open questions, feasibility | Product owner approves scope and content assumptions |
| 1. Design exploration | Three directions, recommendation, responsive key screens | **Owner approves design direction** |
| 2. Foundation | Repository setup, architecture, tokens/components, content schema, CI | Architecture and foundation review |
| 3. Core portfolio | Home, about, experience, projects, case studies, contact, 404 | Functional review with real approved content |
| 4. AI assistant | Public knowledge source, retrieval, chat UI, safeguards, evaluation | AI accuracy/security/cost gate |
| 5. Quality and launch | Accessibility, performance, SEO, security, tests, deployment | Launch checklist and owner sign-off |
| 6. Iteration | Notes, search, scheduling, analytics, richer interactions | Prioritized by actual feedback |

**Important:** Build vertical slices. Do not complete an elaborate UI library or AI infrastructure before a real end-to-end portfolio journey works.

## 12. Orca operating model

GPT Astra 6.3, the primary orchestrator and owner's direct point of contact, owns discovery, planning, implementation, design proposals, architecture, verification, integration and communication. The former fixed nine-role team is superseded; optional general-purpose subagents may be delegated bounded tasks only when useful.

- Start with read-only planning and obtain explicit plan approval before worktree creation, executor dispatch, file modification or workspace-changing commands.
- After approval, use isolated Git worktrees for independent executor tasks. Prefer fast, low-cost OpenCode Go models: DeepSeek V4.1 Flash 1214 (primary implementation), Hy4 Flash (lightweight tasks), and MiMo V2.6 Flash (secondary coding executor); when OpenCode Go usage/quota is exhausted, continue on Gemini 4 Helium via the owner's Gemini subscription. The Go 5-hour, weekly and monthly paid-model allowances are shared; switching Go models does not restore exhausted quota. Optimize cost per completed task and do not enable pay-as-you-go without owner approval. Verify configured aliases/availability, preserve worktree/commit state, and report unavailable fallback rather than silently switching to other paid services.
- Coordinate one prioritized backlog and respect dependencies; avoid overlapping edits.
- Delegate research, independent review, testing or isolated implementation only when it saves time or improves quality.
- Review and validate all subagent outputs; the primary agent remains accountable.
- Use Orca Artifacts for interactive design reviews; do not use external design-platform MCP integrations.
- Map implementation to requirement IDs and acceptance evidence proportionate to the task.
- Escalate changes to scope, design, architecture, recurring cost, public content, security posture or production deployment.
- Never invent credentials, production URLs, company details, metrics or contact addresses.
- Respond directly in Indonesian in all owner-facing chat, summaries, questions and reports from the first response.

## 13. Testing and acceptance matrix

| Area | Minimum test | Pass condition |
|---|---|---|
| Routing | Direct load, internal navigation, browser history, 404 | All core routes work |
| Responsive | 320px mobile through wide desktop, portrait/landscape | No clipped content, inaccessible actions, or unintended horizontal scrolling |
| Projects | Filters, missing media, private link handling | Correct content and graceful fallbacks |
| Content | Source verification and publication status | No unapproved/fabricated facts |
| Contact | Valid/invalid inputs, spam handling, provider failure | Only confirmed delivery displays success |
| Assistant | Grounded, unknown, malicious, and page-context prompts | Correct citations, uncertainty, bounded behavior, no secret leakage |
| Accessibility | Keyboard, screen-reader smoke tests, automated audit | No critical blockers; target WCAG 2.2 AA |
| Performance | Lighthouse and real-browser Core Web Vitals checks | Targets met or exceptions documented and approved |
| Security | Dependency audit, secret scan, abuse tests | No unresolved critical/high findings |
| Deployment | Clean build, staging smoke test, rollback rehearsal | Repeatable launch and recovery |

## 14. Definition of done

MVP is complete only when:

- Core routes and navigation work on mobile and desktop.
- Design direction was explicitly approved by the owner.
- Published copy and case studies are verified and approved.
- Contact route is functional and honestly reports delivery status.
- Assistant is grounded, optional, protected, evaluated, and has a usable fallback.
- Accessibility, performance, SEO, security, and regression checks are documented.
- Build, environment setup, deployment, and rollback instructions are reproducible.
- No placeholders masquerade as production features or fabricated evidence.
- Owner has reviewed the deployed staging site and authorized production launch.

## 15. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Design does not meet expectations | Three divergent directions and explicit approval gate |
| Thin or unverified content | Content inventory first; no invented metrics; defer unsupported sections |
| AI hallucinations | Approved corpus, source links, abstention, evaluation suite |
| AI cost/abuse | Rate limits, usage caps, provider abstraction, graceful shutdown |
| Scope creep / overengineering | P0/P1 split, ADRs, vertical slices, no unnecessary services |
| Employer confidentiality | Review and redact case studies before publication |
| Contact failure or spam | Delivery verification, abuse controls, fallback method |
| Poor mobile UX | Early responsive prototypes and device-width testing |

## 16. Open questions for owner approval

These are not blockers to starting discovery, but must be resolved before relevant features ship:

1. Preferred public display name, domain, and professional positioning statement.
2. Approved resume, work history dates, profile links, contact details, and project artifacts.
3. Which projects are public, private, anonymized, or excluded entirely?
4. Should the site be English-only initially or bilingual (English/Indonesian)?
5. Is a contact form preferred over direct email? Which destination and service are authorized?
6. What monthly budget is acceptable for hosting, AI inference, and email delivery?
7. Is a blog required at launch, or can the Notes page remain unpublished until content is ready?
8. Which analytics, if any, may be collected and retained?

## 17. Initial engineering agent instruction

Read [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) and [ORCA_START.md](ORCA_START.md) alongside this PRD. Begin with read-only Phase 0 planning: reconcile the actual repository and previous prototype with historical requirements. Produce an evidence-based discovery report and prioritized plan in Indonesian. Use Orca Artifacts for three materially distinct interactive directions, subject to owner approval before full implementation. Do not assume historical prototypes are final. Wait for explicit plan approval before creating worktrees or delegating execution. Delegate to general-purpose executors only when beneficial, using the model routing rules in ORCA_START.md. Preserve existing working functionality and do not authorize publication of unverified content, paid services or production deployment without approval.

---

**Document control:** This PRD defines *what* to build and *how success is evaluated*. Visual design and detailed technical choices are delegated to the responsible agents, subject to owner approval and the requirements above.
