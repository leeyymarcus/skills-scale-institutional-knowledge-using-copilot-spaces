# OctoAcme Project Management Docs

This README indexes the OctoAcme project management process documents and provides a brief summary of our approach. Use the links below to open the full documents in the docs/ folder.

## Project management processes (brief)
OctoAcme runs projects with a clear, iterative lifecycle that begins with a lightweight initiation (a Project One‑pager and stakeholder alignment) and moves through planning, execution, release, and retrospective phases. Planning breaks approved initiatives into shippable increments with prioritized backlogs, acceptance criteria, estimates, a Definition of Done, and an explicit release/milestone plan. Day‑to‑day execution is managed on a project board with standard columns (Backlog, Ready, In Progress, In Review, QA, Done) and a pull‑request workflow that favors small, well‑described PRs (include an issue link and acceptance criteria, run CI and linting, require approvals) to keep changes reviewable and automated checks passing before merge.

Roles and responsibilities are explicit: Product Managers set outcomes and success metrics, Project Managers coordinate delivery, schedules, risks, and communications, Developers implement and test, QA validates acceptance, and Stakeholders provide inputs and approvals. These personas drive who owns each artifact — e.g., the PM owns the timeline and risk register, PdM owns the one‑pager and metrics, and developers and QA share responsibility for tests and DoD. The docs also suggest using persona prompts in exercises so role expectations are consistently applied across scenarios.

Communication and cadence are structured to keep stakeholders aligned and risks visible. The team uses daily standups for immediate progress and blocker triage, a weekly delivery sync for progress and risk discussion, sprint demos/reviews at milestones, and monthly or milestone stakeholder updates. Templates and checklists (weekly status, release notes, escalation paths) standardize reporting; the risk register and explicit escalation levels (team → PM → Product Lead → Sponsor) ensure timely escalation of business‑impacting issues. For changes to process docs, use the issue template 'Add Content to Project Management Process Docs' to propose updates or new docs.

Quality assurance is woven into the pipeline: unit and integration tests are required for new logic, end‑to‑end smoke tests verify critical flows before release, CI enforces automated testing and security scanning, and manual QA is used for acceptance when needed. Pre‑release requirements include passing CI/security scans, drafted release notes, rollback plans, and staging smoke tests; post‑release verification and incident playbooks (including rollback and blameless retrospectives) close the loop. Continuous improvement is formalized through regular retrospectives that produce prioritized action items tracked in the backlog so improvements are measurable and integrated into future iterations.

## Process documents
- [Project Management Overview](docs/octoacme-project-management-overview.md) — concise intro to how OctoAcme runs projects, roles, and key artifacts.
- [Project Initiation Guide](docs/octoacme-project-initiation.md) — how to validate ideas, create the one-pager, and gate into planning.
- [Project Planning](docs/octoacme-project-planning.md) — turning approved initiatives into release plans and backlogs.
- [Execution & Tracking](docs/octoacme-execution-and-tracking.md) — team rhythm, workflows, PR conventions, and tracking.
- [Release & Deployment](docs/octoacme-release-and-deployment.md) — release types, pre-release checklist, and rollback playbook.
- [Retrospective & Continuous Improvement](docs/octoacme-retrospective-and-continuous-improvement.md) — running retrospectives and tracking action items.
- [Risk Management & Communication](docs/octoacme-risks-and-communication.md) — risk register, stakeholder comms, and escalation paths.
- [Roles & Personas](docs/octoacme-roles-and-personas.md) — role descriptions and responsibilities used across the docs.

## How to contribute
If you'd like to add or update a process doc, use the existing issue template "Add Content to Project Management Process Docs" and select the target document (or '<new document>'). This PR will be linked to issue #2.

## Acceptance Criteria
- [x] Content aligns with existing process docs
- [x] Update improves clarity or closes a documented gap
- [ ] Proposed content has been reviewed with stakeholders (if needed)
