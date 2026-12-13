# OctoAcme Project Management Docs

## Project management processes

OctoAcme uses a five-stage lifecycle: initiation validates the business need, measurable outcomes, stakeholders, timeline, resources, and initial risks; planning turns approved work into prioritized, estimated backlog items with owners, acceptance criteria, dependencies, milestones, a release plan, and a Definition of Done; execution delivers and tracks small increments; release deploys and verifies changes; and retrospectives capture learnings and owned improvement actions. Project Managers coordinate schedules, risks, dependencies, meetings, and communications, while Product Managers define outcomes and success metrics. Developers implement and test features, QA validates acceptance, and stakeholders provide approvals and inputs.

Delivery is managed through project boards from Backlog through Ready, In Progress, In Review, QA, and Done. Pull requests should remain small, link to issues and acceptance criteria, pass automated tests and linting, and receive at least one approval before merging. Teams track progress, velocity, burndowns, risks, and operational signals while maintaining a transparent, single source of truth for plans, status, decisions, and dependencies.

Communication follows a regular cadence: PM–PdM alignment, twice-weekly delivery standups or an agreed alternative, weekly status updates, milestone or monthly stakeholder updates, demos, and ad-hoc escalation. Risk and dependency issues move from team-level triage to the PM and Product Lead, then to sponsors for material business impact. Security incidents follow the dedicated security incident runbook and involve the Security on-call team.

Quality assurance combines unit and integration tests, end-to-end smoke tests for critical flows, CI linting and security scans, and manual QA where needed. Releases require passing CI and security checks, accepted criteria, release notes, rollback or mitigation plans, and smoke testing before and after deployment. Retrospectives emphasize psychological safety and prioritize a small number of actionable improvements with owners and due dates, then review their impact in later delivery cycles.

## Documentation

- [Project Management Overview](octoacme-project-management-overview.md)
- [Project Initiation Guide](octoacme-project-initiation.md)
- [Project Planning Guide](octoacme-project-planning.md)
- [Execution and Tracking](octoacme-execution-and-tracking.md)
- [Risk Management and Communication](octoacme-risks-and-communication.md)
- [Release and Deployment Guide](octoacme-release-and-deployment.md)
- [Retrospective and Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)
- [Roles and Personas](octoacme-roles-and-personas.md)
