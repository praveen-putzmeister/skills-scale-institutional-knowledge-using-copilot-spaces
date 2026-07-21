# OctoAcme Project Management Docs

This README serves as the entry point to OctoAcme's project management documentation. It gives readers a quick overview of the project management approach and links to each supporting document in the `docs/` folder.

## Summary of OctoAcme Project Management Processes

OctoAcme follows a structured, lifecycle-based approach to project management that spans five phases: **Initiation, Planning, Execution, Release, and Close & Retrospective**. Every project begins with a lightweight one-pager capturing the problem statement, SMART goals, success metrics, stakeholder list, and a high-level timeline. Work only advances to planning once success metrics are clear, stakeholders are aligned, and team availability is confirmed. This deliberate decision gate prevents wasted effort and ensures every project has a validated business need before resources are committed.

The team is organized around clearly defined **roles and personas**: a Project Manager (PM) who coordinates delivery, schedules, and risk; a Product Manager (PdM) who owns the backlog and success metrics; Developers who implement and test features; and QA who validates acceptance criteria. Planning translates approved initiatives into a prioritized backlog with T-shirt sizing or story points, a defined Definition of Done, a release milestone map, and a Risk Register tracking impact, likelihood, owner, and mitigation per risk. Cross-team dependencies are surfaced on the project board and escalated during weekly syncs, with a clear three-level escalation path from team triage → PM/Product Lead → Sponsor for business-impacting blockers.

**Communication and execution cadence** is kept lightweight but consistent. Daily 15-minute standups focus on progress and blockers, weekly delivery syncs cover updates and flagged risks, and monthly stakeholder updates maintain executive visibility. Pull Requests are kept small (≤ 400 lines where possible), must link to an issue with acceptance criteria, pass automated CI tests and linting, and require at least one approval before merging. The project board uses a standard column flow — Backlog → Ready → In Progress → In Review → QA → Done — giving all team members real-time visibility into delivery status.

**Quality and continuous improvement** are built into every phase. CI pipelines enforce unit tests, integration tests, security scanning, and linting on every PR, while end-to-end smoke tests gate critical releases. Releases are categorized as Patch, Minor, or Major, each requiring passing CI, signed-off acceptance criteria, drafted release notes, and a documented rollback plan before deployment. After every sprint, release, or incident, the team runs a timeboxed retrospective structured around what went well, what could improve, and 2–3 prioritized action items with clear owners and due dates. Those action items feed directly back into the project backlog, creating a closed-loop culture of measurable, iterative improvement.

## Documents

- [OctoAcme Project Management Overview](octoacme-project-management-overview.md)
- [OctoAcme Project Initiation Guide](octoacme-project-initiation.md)
- [OctoAcme Project Planning](octoacme-project-planning.md)
- [OctoAcme Execution & Tracking](octoacme-execution-and-tracking.md)
- [OctoAcme Risk Management & Communication](octoacme-risks-and-communication.md)
- [OctoAcme Release & Deployment Guide](octoacme-release-and-deployment.md)
- [OctoAcme Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)
- [OctoAcme Personas](octoacme-roles-and-personas.md)
