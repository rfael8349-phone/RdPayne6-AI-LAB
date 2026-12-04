# RdPayne6 AI LAB — Master Plan

## Mission
Provide one documented, repeatable manual process for using multiple AI assistants across RdPayne6 projects.

## Director
RdPayne6 owns priorities, scope, approvals, credentials, releases, and final decisions.

## AI responsibilities
- ChatGPT: project coordination, task decomposition, synthesis, documentation.
- Claude: engineering implementation and code-level review when source access is provided.
- Gemini: independent research, feasibility analysis, UX review, and audit.

Roles are defaults, not claims that one model is universally superior. Assignments may change based on task and available capabilities.

## Manual operating cycle
1. Director states the desired outcome.
2. ChatGPT prepares a bounded task packet and acceptance criteria.
3. Gemini independently reviews feasibility and risks.
4. Director resolves scope and approves the task packet.
5. Claude implements against the supplied repository snapshot or connected repository.
6. Gemini audits the proposed result independently.
7. ChatGPT consolidates findings and prepares a verification checklist.
8. Director reviews evidence, approves or rejects changes, and authorizes integration.
9. Update project status, decisions, and changelog.

## Status vocabulary
- Proposed: idea only.
- Planned: requirements documented.
- In progress: work actively underway.
- Implemented: code/content exists.
- Verified: acceptance checks have passed with recorded evidence.
- Blocked: a dependency prevents progress.
- Archived: no longer active.

Never use Implemented and Verified interchangeably.

## Source of truth
- Source code: each project's own repository and approved branch.
- AI LAB: project briefs, architecture notes, decisions, task packets, audit reports, and status.
- External AI chat histories are not authoritative records; copy durable outcomes into this repository.

## Initial portfolio
See PROJECT-REGISTER.md. The first pilot dossier is MUSICtools.

## Device-first policy
The director primarily uses an iPhone. Keep documents Markdown-based, concise, mobile-readable, and easy to copy into ChatGPT, Claude, and Gemini.

## Change control
No production changes, destructive operations, dependency upgrades, secrets handling, or release publication without explicit director approval.

## Review cadence
At the end of each task, record outcome, evidence, unresolved risks, next action, and responsible party.
