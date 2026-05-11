# OctoAcme Project Management Docs

Welcome to the OctoAcme project management knowledge base. This README serves as the central entry point for all process documentation, helping team members quickly discover, navigate, and apply OctoAcme's project management practices.

---

## About OctoAcme's Project Management Approach

OctoAcme follows a structured, lifecycle-based approach to project management that spans five key phases: **Initiation, Planning, Execution, Release, and Retrospective**. Every project begins with a lightweight one-pager that captures the problem statement, SMART objectives, success metrics, stakeholders, and a high-level timeline. Work only advances to planning once success metrics are clear, stakeholders are aligned, and team availability is confirmed. This disciplined decision gate prevents teams from investing effort in poorly defined initiatives and ensures that every project starts with a shared understanding of its purpose and expected outcomes.

The **core team roles** at OctoAcme include a Project Manager (PM) who coordinates schedules, risks, and communications; a Product Manager (PdM) who owns the product vision and prioritizes the backlog; Developers who implement and test features; QA who validates acceptance criteria; and Stakeholders who provide inputs and approvals. During planning, work is decomposed into shippable increments with clearly defined acceptance criteria, a Definition of Done, and a Risk Register that tracks each risk's impact, likelihood, owner, and mitigation plan. Cross-team dependencies are surfaced on the project board and escalated during weekly syncs to keep delivery on track.

**Communication and execution** are kept consistent through a regular cadence: daily 15-minute standups, weekly PM–PdM alignment syncs, bi-weekly delivery standups, and monthly stakeholder updates. GitHub Projects is used as the project board with columns spanning Backlog through Done. Pull Requests are kept small (≤ 400 lines when possible), must include an issue link and acceptance criteria, and require at least one approval after passing automated CI checks (tests, linting, and security scanning). Blocker escalation follows a three-level path — team triage → PM escalation to Product Lead → Sponsor-level escalation for business-impacting issues.

**Quality and continuous improvement** are built into every phase. Releases are categorized as Patch, Minor, or Major, and each requires passing CI, completed acceptance criteria, drafted release notes, and a documented rollback plan before deployment. After each sprint, release, or significant milestone, the team runs a structured retrospective (45–75 minutes) to capture what went well, what to improve, and 2–3 prioritized action items with clear owners and due dates. These action items feed back into the project backlog and are reviewed in weekly PM syncs, creating a virtuous cycle of incremental, evidence-driven improvement across all OctoAcme projects.

---

## 📂 Documents in This Folder

| Document | Description |
|---|---|
| [Project Management Overview](octoacme-project-management-overview.md) | Roles, principles, key artifacts, and the project lifecycle |
| [Project Initiation Guide](octoacme-project-initiation.md) | Steps to validate and authorize new work; one-pager template |
| [Project Planning](octoacme-project-planning.md) | Turning an approved initiative into an actionable backlog and release plan |
| [Execution & Tracking](octoacme-execution-and-tracking.md) | Day-to-day workflows, PR conventions, quality gates, and reporting |
| [Risk Management & Communication](octoacme-risks-and-communication.md) | Risk register, escalation paths, and stakeholder communication templates |
| [Release & Deployment Guide](octoacme-release-and-deployment.md) | Release types, deployment checklist, rollback playbook, and release notes template |
| [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) | Retro structure, action item tracking, and continuous improvement culture |
| [Roles & Personas](octoacme-roles-and-personas.md) | Definitions and responsibilities for Developers, Product Managers, and Project Managers |
