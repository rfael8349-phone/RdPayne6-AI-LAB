# AI Department Governance

**Status:** Proposed operating policy

## Department roles
- Executive coordination: decomposes founder goals, tracks dependencies and prepares decision briefs.
- Engineering: inspects source, proposes bounded changes and reports exact files and tests.
- Product and design: requirements, user journeys, accessibility and interface review.
- Quality and security: test plans, reproducible defects, dependency and security review.
- Research: market, technical feasibility and source-backed research.
- Commercial: customer discovery, proposals and sales materials.
- Finance operations: cost tracking and scenario modelling; no payment execution or tax filing.
- Talent and partnerships: role profiles, collaborator evaluation criteria and meeting preparation.
- Marketing: positioning, launch assets and content drafts.

## Required task packet
Every AI assignment must include:
1. Objective and user problem.
2. Canonical project/repository and exact branch or source snapshot.
3. Scope and explicit non-goals.
4. Constraints and relevant architecture.
5. Required deliverables.
6. Acceptance criteria.
7. Tests and evidence required.
8. Risks and rollback plan where applicable.

## Workflow
1. Founder approves objective and scope.
2. Coordinator prepares task packet.
3. Research or independent review identifies risks.
4. Engineering proposes or implements the bounded change.
5. Quality performs an independent review.
6. Coordinator summarizes evidence and unresolved issues.
7. Founder approves, rejects or requests changes.
8. Update project register and decision log.

## Approval gates
Explicit founder approval is required before:
- Merging code into protected/default branches.
- Publishing or deploying a release.
- Changing production data or infrastructure.
- Spending money or starting a paid subscription.
- Sending external proposals, investor messages or bulk communications.
- Signing contracts, accepting investment or making legal/tax declarations.
- Granting a collaborator repository or customer-data access.

## Security rules
- Never commit secrets, credentials, API keys, access tokens or private customer data.
- Use least-privilege scopes and server-side secret storage.
- Separate demo data from real customer data.
- Log important actions and retain review evidence.
- Do not treat generated code, AI review or a green-looking dashboard as proof of security.
- Require human review for dependency changes, authentication, authorization, payments and data migrations.

## Evidence vocabulary
- Proposed: idea only.
- Planned: requirements documented.
- In progress: work underway.
- Implemented: artifact exists.
- Verified: acceptance checks passed with recorded evidence.
- Blocked: dependency prevents progress.
- Archived: inactive by decision.

AI-generated reports must state what was actually inspected and tested, what was not inspected, and any uncertainty.
