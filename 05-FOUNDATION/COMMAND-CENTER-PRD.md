# RdPayne6 Command Center — Product Requirements

**Status:** Proposed  
**Canonical planning repository:** RdPayne6-AI-LAB  
**Implementation repository:** To be selected or created after the architecture and prototype review  
**Primary device:** iPhone 14  
**Product type:** Internal, mobile-first web application / PWA

## Purpose
Provide one mobile-friendly control surface for the founder to oversee the company, projects, AI-assisted work, learning, commercial activity and approvals. It must coordinate existing repositories without merging or relocating their source code.

## MVP principles
- Responsive, accessible, fast and usable on iPhone Safari.
- Start as a read-only or manually updated dashboard wherever integrations are not yet authorized.
- Every displayed status must identify its source and last-updated time.
- Manual workflows must remain usable if an AI provider or integration is unavailable.
- Use least-privilege access and keep secrets out of client-side code.
- No autonomous merge, release, spending, contract signature or external outreach.

## MVP modules
1. Executive dashboard — company status, active projects, blockers and next decisions.
2. Project portfolio — canonical repository URL, purpose, status, owner, risks and next milestone.
3. Task desk — task brief, acceptance criteria, assignee, status and evidence.
4. AI departments — role descriptions, assigned tasks, outputs and review status; initially human-triggered.
5. Approval queue — explicit founder decisions for code changes, merges, releases, spending and external commitments.
6. Quality center — test plans, run results, defects and verification evidence.
7. Founder Academy — learning path, lessons, practical exercises and skill assessments.
8. Business CRM — prospective clients, needs, next action and consent-aware contact history.
9. Finance overview — manually entered budget, recurring costs, quotes and revenue; not a bank or accounting system.
10. Knowledge base — links to decisions, architecture, handoff packets and audit reports in AI LAB.

## Initial portfolio to register
- MUSICtools DAW — https://github.com/rfael8349-phone/MUSICTOOLS-DAW-2
- MUSICtools Video — https://github.com/rfael8349-phone/MUSICtools-Video
- RdPayne6 AI LAB — https://github.com/rfael8349-phone/RdPayne6-AI-LAB
- UnHolly — https://github.com/rfael8349-phone/UnHolly-Date-App
- RetroUniverse — https://github.com/rfael8349-phone/RetroUniverse
- Universal Business Suite — https://github.com/rfael8349-phone/Universal-Business-Suite
- RdPayne6 Audio Intelligence — https://github.com/rfael8349-phone/RdPayne6-Audio-Intelligence
- CuloGordo — https://github.com/rfael8349-phone/CuloGordo

These are portfolio references, not claims that every project is production-ready.

## MVP acceptance criteria
- Founder can open the dashboard on iPhone and navigate all modules.
- Founder can create/edit a project record and task record.
- Each project links to its canonical GitHub repository.
- AI task handoffs have a defined input, output and acceptance checklist.
- Approval-required actions are visibly blocked until the founder approves.
- No secret or token is embedded in frontend code or committed to the repository.
- Empty, loading, error and offline states are designed.
- The system clearly distinguishes Proposed, Planned, In progress, Implemented, Verified, Blocked and Archived.

## Phased delivery
### Phase 0 — Blueprint
Document product boundaries, data model, security model and screen map.

### Phase 1 — Local prototype
Build responsive navigation, dashboard, portfolio, tasks, departments and approval queue using demo data. No production credentials.

### Phase 2 — GitHub read integration
Add authenticated, least-privilege repository and workflow visibility through a secure server-side integration. Never expose tokens in browser code.

### Phase 3 — Controlled task automation
Allow founder-triggered task creation, branch/PR workflows and test reports. Human approval remains mandatory for merges and releases.

### Phase 4 — Commercial operations
Add a lightweight CRM and quote pipeline, then validated reporting. Financial/accounting compliance remains separate.

## Architecture decision gates
Before choosing a stack or creating the implementation repository, inspect the existing Universal Business Suite prototype and determine whether any reusable components can be extracted without coupling the products. The Command Center is an internal operations tool, not the POS/business-management product.

## Out of scope until separately approved
- Autonomous code merges or production deployment.
- Storing API keys, passwords, customer secrets or payment-card data.
- Automated cold outreach.
- AI making binding legal, tax, investment or employment decisions.
