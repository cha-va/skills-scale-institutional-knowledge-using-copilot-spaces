# OctoAcme Project Management Docs – README

## Summary
This README introduces OctoAcme's project management processes for new and existing team members. It summarizes core principles, lifecycle stages, and key roles for project delivery.

---

## OctoAcme Project Management Summary

OctoAcme follows a customer-first, iterative delivery approach with clear ownership and data-informed decision-making. The framework spans five key lifecycle phases: **Initiation**, **Planning**, **Execution**, **Release**, and **Close & Retrospective**. At the heart of the model are three core roles—Project Manager (PM), Product Manager (PdM), and delivery team (developers, QA)—each with distinct responsibilities. The PM coordinates schedules, risks, and communications; the PdM defines outcomes and prioritizes the backlog; and developers implement features while collaborating on design and testability. This role clarity ensures accountability and reduces silos across cross-functional projects.

The execution phase is anchored by a structured team rhythm: daily standups for progress and blockers, weekly delivery syncs for status and risk reviews, and sprint-based iteration with small PRs, automated CI/CD, and at least one code review approval. The project board uses standardized columns—Backlog, Ready, In Progress, In Review, QA, Done—to maintain visibility. Risk and dependency management are embedded throughout: risks are captured in a register with ID, impact, likelihood, owner, and mitigation plan, and escalated through team-level triage → PM → Product Lead → Sponsor. Weekly status updates cover progress, next steps, risks/blockers, and decisions needed, ensuring transparency with stakeholders and support teams.

Quality is enforced through multiple layers: unit tests for new logic, integration tests where applicable, end-to-end smoke tests before release, and security scanning in CI. Before any release—whether patch, minor, or major—the team must verify acceptance criteria are met, PRs are merged, CI/security scans pass, and release notes and rollback plans are documented. The pre-release workflow includes staging deployment with smoke tests, production deployment (preferably automated), and post-deploy verification. Should a deployment fail or cause critical issues, the team triggers incident response, executes a rollback if necessary, and conducts a blameless retrospective to capture root cause and action items.

After each sprint, release, or milestone, the team holds a 45–75 minute retrospective to capture what went well, what could improve, and 2–3 prioritized action items with clear owners and due dates. These action items feed back into the project backlog, and progress is reviewed weekly in PM syncs. This emphasis on measurement, feedback, and iterative refinement—combined with psychological safety and accessible documentation (stored in `docs/` and `.copilot/`)—enables new team members to quickly understand processes while maintaining consistency across all cross-functional projects.

---

## Docs Quick Links

- [Project Management Overview](octoacme-project-management-overview.md) — Concise introduction to OctoAcme's approach, roles, and key artifacts
- [Project Initiation Guide](octoacme-project-initiation.md) — Steps to validate, authorize, and align stakeholders on new work
- [Project Planning](octoacme-project-planning.md) — Breaking initiatives into actionable backlogs and shippable increments
- [Execution & Tracking](octoacme-execution-and-tracking.md) — Day-to-day delivery workflows, team rhythm, and quality standards
- [Risk Management & Communication](octoacme-risks-and-communication.md) — Identifying, managing, and communicating risks and dependencies
- [Release & Deployment Guide](octoacme-release-and-deployment.md) — Standardized release processes and deployment checklists
- [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) — Capturing learnings and converting them into improvements
- [Roles & Personas](octoacme-roles-and-personas.md) — Definitions of key project roles and their responsibilities

---

## Purpose
Make essential process references clear and accessible for all team members and contributors. This README supports consistent onboarding, navigation, and cross-project learning, reflecting OctoAcme's mission to centralize, standardize, and evolve resilient project management practices.

---

## How to Use These Docs
- Keep the Project Charter or One-pager updated in your project repo
- Add process-specific docs to `.copilot/` if you want Copilot Spaces to use them as context
- Reference relevant process docs during project kickoffs and planning sessions
- Submit updates or improvements via the [Add Content to Process Docs issue template](.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml)
