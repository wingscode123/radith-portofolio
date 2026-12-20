# Portfolio Website Redesign — Project Context

> Consolidated project memory | Updated 20 December 2026 | Status: Design exploration / repository discovery

## 1. Purpose and status
This document is the shared source of truth for continuing the portfolio redesign in Orca. It records discussions, decisions, proposals, rejected directions, and outstanding questions. It is not a final approved design or a replacement for the original PRD.

- Working title: RadithOS (provisional).
- Owner: AI Engineer focused on Generative AI, AI agents, automation, and applied AI engineering.
- Development environment: Orca, using GPT Astra 6.3 as the primary orchestrator with optional general-purpose executors. The previous fixed-role team has been retired.
- Current stage: design exploration and interactive prototyping. No final visual concept or technical stack has been approved.

## 2. Product vision
Build a distinctive personal portfolio that communicates professional credibility and demonstrates engineering capabilities through a usable interactive experience. The portfolio must serve recruiters, engineers, and prospective collaborators, not merely showcase visual effects.

Primary improvement areas:
- Design and user experience: memorable, intuitive, responsive, accessible.
- Chatbot: evolve into a grounded, context-aware AI Copilot.
- Contact integration: reduce friction for professional opportunities and collaboration.
- Project storytelling: communicate problems, architecture, implementation, outcomes, and trade-offs.
- Engineering quality: maintainability, security, performance, SEO, and avoidance of AI slop and overengineering.

## 3. Design history and decisions
| Iteration | Direction | Status |
|---|---|---|
| Initial | Minimalist Tech, dark/light theme, floating assistant | Initially selected for exploration; subsequent designs did not satisfy owner |
| Prototype v1 | Monochrome editorial layout and asymmetric bento grid, based on two supplied references | Not approved |
| Hallmark edition | Redesign using principles from Nutlope Hallmark | Not approved; official render audit incomplete |
| Desktop-OS | Inspired by PostHog's desktop metaphor and low-poly environment | Latest exploration direction; not final approval |
| Three desktop variants | Personal Desktop, Engineering Workstation, Interactive Diorama | Interactive HTML produced; awaiting evaluation |

The owner explicitly requested that the original PRD not prescribe visual design. The primary agent should retain creative autonomy in design discovery, optionally delegating to general-purpose subagents. Do not treat earlier prototypes, colors, fonts, layouts, or wallpapers as approved. The latest Desktop-OS direction is a candidate product experience, not a mandate to copy PostHog.

## 4. References and design principles
Earlier references: [Brittany Chiang](https://brittanychiang.com/), [Bruno Simon](https://bruno-simon.com/), [Josh Comeau](https://www.joshwcomeau.com/), [Rauno Freiberg](https://rauno.me/), [Lee Robinson](https://leerob.com/), [Anthony Fu](https://antfu.me/).

Desktop references: [PostHog](https://posthog.com/), [daedalOS](https://dustinbrett.com/), [Puter](https://puter.com/), and Bruno Simon. AI assistant references discussed: [Cameron Rye](https://rye.dev/blog/building-ask-rag-portfolio-chatbot/), [Joseph Chen](https://www.josephchenux.com/case-study/ask-assistant), [askJun](https://askjun.org/). These are historical discussion references, not newly verified benchmarks.

Design approaches: desktop metaphor, OS-inspired UI, skeuomorphism, immersive experiential web design, low-poly 3D diorama. Apply Jakob's Law, Gestalt grouping, Fitts's Law, Hick's Law, progressive disclosure, visual hierarchy, and user control. Consult [Hallmark](https://github.com/nutlope/hallmark) where appropriate; do not claim compliance without running its applicable checks.

Principles: portfolio first, operating system second; functionality before gimmicks; AI as a capability rather than decoration. Avoid generic gradients, unnecessary cards, fake metrics, excessive motion, and visual complexity without purpose.

## 5. Three interactive design candidates
| Candidate | Navigation | Character | Trade-off |
|---|---|---|---|
| Personal Desktop | Desktop shortcuts and dock | Familiar, warm, personal | Must make key content discoverable |
| Engineering Workstation | Persistent sidebar, app launcher, optional terminal | Structured, technical, professional | Less immersive but efficient |
| Interactive Diorama | Desktop shortcuts and spatial hotspots | Playful, exploratory, memorable | Higher asset, accessibility and performance complexity |

Possible environments (not approved): AI Laboratory, Engineer's Room, Engineering Island, Agent Workspace. Agent Workspace could echo the owner's virtual-office project idea without exposing actual running agents or private device data.

The owner specifically clarified that design exploration deliverables must be interactive artifacts, not merely generated mockup images. Use Orca Artifacts directly for all new design exploration and review. Do not use or configure external design-platform MCP integrations. Prototypes should enable meaningful comparison of navigation and interactions.

## 6. Information architecture and functional scope
| Module | Requirements |
|---|---|
| Desktop | Main entry, discoverable shortcuts, dock or launcher, optional search |
| Personal Profile | Biography, education, expertise, professional interests |
| Career Explorer | Work experience, responsibilities, verified contributions |
| Project Explorer | Browse, search and filter projects |
| Project Viewer | Detailed engineering case studies and approved links |
| Research Lab | Research, experiments and optional live demonstrations |
| Engineering Notes | Technical articles and research notes |
| Resume Viewer | Preview and download approved CV |
| AI Copilot | Floating/system-level assistant, grounded answers and navigation |
| Communication Center | Contact form, email, LinkedIn, GitHub, optional scheduling |
| Terminal | Optional sandboxed portfolio commands, never real shell access |
| Settings | Theme, motion and experience preferences where appropriate |
| Classic View | Proposed conventional, recruiter-friendly alternative |

Case study structure: Problem → Constraints → Architecture → Implementation → Results → Trade-offs → Lessons Learned. Only publish verified results and approved screenshots. Never invent achievements or expose confidential employer information.

Potential research showcase: comparative retrieval approaches for multi-hop question answering. Confirm publication-ready details, dataset and results with owner before release.

## 7. Desktop experience requirements (proposed)
- Open, close, focus, minimize, maximize, drag and resize application windows where appropriate.
- Provide direct routes to content, browser back/forward support, keyboard navigation, visible focus and accessible labels.
- Preserve core content access without requiring 3D interaction, terminal commands, or AI.
- Mobile should use an appropriate responsive app launcher or conventional page layout rather than shrinking desktop windows.
- Proposed dual experience architecture: Workspace Mode and Classic Mode sharing one content layer and backend. Final approval pending.
- Prefer static rendered wallpaper for MVP; real-time 3D, animated characters and hotspots can be evaluated later.

## 8. AI Copilot
The assistant should answer questions about approved portfolio content and help visitors navigate the website. Suggested questions, streaming responses, citations/source links, page context, project recommendations, document discovery, bilingual Indonesian/English support, and graceful fallback are desired capabilities.

Proposed internal tools:
```text
search_portfolio()
get_project_details()
get_professional_experience()
open_application()
navigate_to_project()
show_resume()
prepare_contact_message()
```

Use an allowlisted action interface. Do not permit arbitrary execution, unrestricted external requests, or sending messages/booking meetings without explicit visitor confirmation. Keep API keys server-side, validate inputs, rate-limit requests, handle prompt injection, and minimize retained personal data. Do not include confidential work material in the knowledge base. Begin with structured content; add vector retrieval only if justified by evaluation. No multi-agent backend or MCP server is required solely for the portfolio chatbot.

## 9. Contact and conversion
Support professional opportunities, engineering collaboration, and optional meeting requests. Contact form should collect name, email, purpose and message, with validation, spam prevention, clear success/error states and verified delivery. Provide direct contact alternatives independent of AI. Confirm actual addresses, social URLs and scheduling provider with owner.

## 10. Technical direction (recommendations, not decisions)
Audit the existing repository before choosing or changing the stack. Earlier proposals included Next.js/TypeScript, Tailwind, accessible UI components, Motion, Zustand, react-rnd, MDX, FastAPI or an AI SDK, and Vercel or existing infrastructure. Three.js/React Three Fiber and Blender/glTF were proposed only for optional real-time 3D. Choose the simplest architecture justified by requirements; reuse existing working components and avoid unnecessary migrations.

Keep core content independent of AI availability. Use shared content for desktop, classic view and assistant. Establish SEO metadata, indexable routes, error handling, CI checks, and privacy-conscious analytics where justified.

## 11. Delivery and quality gates
- Phase 0: audit current code/content, benchmark, requirements discovery, three distinct interactive design proposals; owner selects direction before full implementation.
- Phase 1: approved shell, navigation, routing, responsive behavior and accessibility foundation.
- Phase 2: profile, career, projects, research, notes, resume and contact.
- Phase 3: grounded AI Copilot, tool calling, security and evaluation.
- Phase 4: optional immersive enhancements after core experience is stable.
- Phase 5: production readiness, SEO, performance, security, testing and deployment.

Proposed acceptance targets: Lighthouse accessibility >=95; Core Web Vitals in the good range; no mobile horizontal overflow; keyboard-accessible navigation; verified contact delivery; no fabricated professional claims; AI answers grounded in approved content; working direct links and graceful fallback. Test real browsers and mobile layouts. Run applicable Hallmark checks if used and disclose failures or waivers. These are targets, not measured results.

## 12. Orca workflow (current decision)

GPT Astra 6.3 is the primary orchestrator and the owner's direct point of contact. It owns the project end-to-end. It may dynamically delegate independent research, review, testing or isolated implementation to general-purpose subagents when it improves efficiency. There are no permanent specialized roles. Validate delegated results, prevent conflicting edits and maintain one consolidated progress report.

Planning is read-only initially. Do not create worktrees, dispatch executors, change code or run workspace-changing operations before explicit plan approval. During approved execution, isolate independent tasks in Git worktrees and prioritize low-cost, fast OpenCode Go models: DeepSeek V4.1 Flash 1214 (primary implementation), Hy4 Flash (lightweight tasks), and MiMo V2.6 Flash (secondary coding executor). When OpenCode Go usage/quota is exhausted, continue remaining tasks on Gemini 4 Helium via the owner's Gemini subscription, using preserved worktree/commit state. The Go 5-hour, weekly and monthly paid-model allowances are shared; switching Go models does not restore exhausted quota. Optimize cost per completed task and do not enable pay-as-you-go without owner approval. Verify configured aliases and actual availability; report blockers rather than silently switching to other paid services.

All owner-facing replies, questions, reports and recommendations must be in natural Indonesian from the first response. Use Orca Artifacts for interactive design prototypes and review; no external design-platform MCP integrations. See [ORCA_START.md](ORCA_START.md).

Require owner approval for major product, design, architecture and cost decisions. Do not begin full implementation before discovery and design approval.

## 13. Artifact inventory
Historical filenames from the conversation (not all available in this repository):
- [PRD.md](PRD.md): original design-neutral PRD, revised for the current Orca workflow.
- `radith-portfolio/index.html`: earlier prototype; not approved.
- `radith-portfolio-prototype.zip`: original prototype package.
- `radith-portfolio-hallmark.zip`: Hallmark iteration; not approved.
- [desktop-portfolio-interactive.html](prototypes/desktop-portfolio-interactive.html): historical three-concept interactive prototype, with illustrative profile/research details generalized for the public repository. Not approved for production.
- Generated visual concept boards: exploratory references only.

Previous reports state JavaScript syntax was checked for the interactive prototype, but browser interaction testing and official Hallmark render audit were not completed. AI responses and contact submission were simulated; diorama was not real-time 3D. These reports have not been independently reverified for this consolidation.

## 14. Repository snapshot (20 December 2026)

- Repository: https://github.com/wingscode123/radith-portofolio
- Existing code baseline: main at `505c53a1327ba8db8e2337a1a319b660b6cb1424` at the time of inspection.
- React 19.2, Vite 7.2, Tailwind CSS 3.4, Framer Motion 12, Lenis, Lucide React; JavaScript/JSX; README identifies Vercel as deployment platform.
- Existing sections: Navbar, Hero, About, Experience, Projects, Contact, Footer; Announcement and downloadable CV also present. `src/App.jsx` selects announcement vs portfolio via maintenance-mode configuration.
- Content is centralized in `src/constants/index.js`. No new redesign implementation, AI Copilot, Desktop OS, separate backend or test suite was identified in the inspected tree. Build/runtime status was not verified.
- Branches observed: main, feat/redesign-announcement, remove-phone-number. Recheck branch/commit state and test locally in Orca before relying on this snapshot.
- Redesign documentation and prototypes are context only, not production implementation.

## 15. Open decisions
- [ ] Review the three interactive concepts and select or combine a direction.
- [ ] Approve visual identity, environment, navigation and interaction model.
- [ ] Decide whether Classic View is required for MVP.
- [ ] Decide static wallpaper versus real-time 3D.
- [ ] Audit existing website/repository and confirm stack.
- [ ] Confirm public content, CV, project assets and contact channels.
- [ ] Update original PRD to v2 if Desktop-OS direction is approved.
- [ ] Approve scope, hosting/AI budget and implementation roadmap.

## 16. Continuation instruction for agents
Read this context, the revised PRD and ORCA_START.md in full, inspect the actual repository and available prototypes, and distinguish approved requirements from proposals. Start with discovery, identify missing information, and present an execution plan with optional delegation and approval gates. Do not recreate rejected designs or assume any prototype is final. Preserve factual content and working functionality. Prefer evidence-based, maintainable implementation over visual gimmicks. Update this document when the owner makes decisions, recording date, decision, rationale and impact.

## 17. Scope of this memory export
This is a consolidated account of the project discussions visible in the conversation, not a verbatim transcript, a new audit of existing artifacts, or a permanent import into ChatGPT Memory. No final design, architecture or production implementation is claimed.
