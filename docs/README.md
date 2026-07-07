# OctoAcme Project Management Docs

This README indexes the OctoAcme project management process documents stored in the docs/ folder and provides a brief summary of the OctoAcme project management processes. Use the links below to open the full documents.

## Project management processes (brief)
OctoAcme follows an iterative, customer-focused delivery approach with clear roles and lightweight artifacts. Key phases include:

- Initiation: capture the problem, stakeholder alignment, and a Project One-pager to decide whether to move into planning.
- Planning: break approved initiatives into a prioritized backlog with acceptance criteria, estimates, a Definition of Done (DoD), and a release plan.
- Execution: implement work through small, well-scoped PRs using the project board and CI (unit, integration, and security checks), with QA and approvals before merging.
- Release & Deployment: follow pre-release checks, run staging smoke tests, use automated pipelines to deploy, and maintain rollback/incident playbooks.
- Retrospective & Continuous Improvement: run retrospectives, create prioritized action items with owners and due dates, and track improvements back into the backlog.

Risk management and escalation paths are embedded throughout planning and weekly syncs to ensure timely communication and mitigation.

## Process documents
- [Project Management Overview](octoacme-project-management-overview.md) — concise intro to how OctoAcme runs projects, roles, and key artifacts.
- [Project Initiation Guide](octoacme-project-initiation.md) — how to validate ideas, create the one-pager, and gate into planning.
- [Project Planning](octoacme-project-planning.md) — turning approved initiatives into release plans and backlogs.
- [Execution & Tracking](octoacme-execution-and-tracking.md) — team rhythm, workflows, PR conventions, and tracking.
- [Release & Deployment](octoacme-release-and-deployment.md) — release types, pre-release checklist, and rollback playbook.
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) — running retrospectives and tracking action items.
- [Risk Management & Communication](octoacme-risks-and-communication.md) — risk register, stakeholder comms, and escalation paths.
- [Roles & Personas](octoacme-roles-and-personas.md) — role descriptions and responsibilities used across the docs.

## How to contribute
Use the issue template 'Add Content to Project Management Process Docs' located in .github/ISSUE_TEMPLATE to propose additions or updates. Select the target document (or '<new document>' for new docs) and provide a summary, rationale, and suggested content.
