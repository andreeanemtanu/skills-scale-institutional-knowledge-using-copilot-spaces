# OctoAcme Project Management Docs

Welcome to OctoAcme's centralized project management process documentation. This repository contains standardized workflows, checklists, and guidance for running cross-functional projects focused on customer value, iterative delivery, and continuous improvement.

## Quick Overview

OctoAcme runs projects using a **five-phase lifecycle** grounded in clear ownership, measurable outcomes, and data-informed decisions:

### Project Lifecycle

1. **Initiation**: Validate business need and create a lightweight Project One-pager that captures the problem statement, success metrics, stakeholders, and initial resource needs. Decision gate: move to planning when success metrics are clear and stakeholder alignment is confirmed.

2. **Planning**: Transform the approved initiative into an actionable backlog with prioritized, estimated work items. Define acceptance criteria, Definition of Done, release milestones, and identify cross-team dependencies and risks.

3. **Execution & Tracking**: Deliver work in small, testable increments using a project board (Backlog → Ready → In Progress → In Review → QA → Done). Maintain a daily rhythm of standups, weekly delivery syncs, and demos. Embed quality through unit tests, integration tests, security scanning in CI, and manual QA for critical flows.

4. **Release & Deployment**: Follow pre-release checklists, run smoke tests, deploy to production using automated pipelines where possible, and maintain rollback plans. Document release notes and known issues.

5. **Retrospective & Continuous Improvement**: After each sprint, release, or milestone, capture learnings in a structured retrospective. Convert insights into prioritized action items with clear owners and due dates.

### Core Roles & Responsibilities

- **Project Manager (PM)**: Coordinates delivery, manages schedules, owns risk registers, and facilitates cross-team communication.
- **Product Manager (PdM)**: Defines outcomes, prioritizes the backlog, and measures success through metrics and user feedback.
- **Developers**: Implement features, write tests, participate in code reviews, and help identify technical risks.
- **QA/Testing**: Validate quality, test acceptance criteria, and ensure Definition of Done is met.
- **Stakeholders**: Provide inputs, approvals, and alignment on priorities and trade-offs.

### Communication & Risk Management

- **Communication Cadence**: Weekly PM-PdM sync, twice-weekly team standups, monthly stakeholder updates, and ad-hoc escalations as needed.
- **Risk Management**: Maintain a Risk Register with ID, description, impact, likelihood, owner, and mitigation plan. Review risks weekly during delivery syncs.
- **Escalation Path**: Team-level triage → PM escalation → Product Lead → Sponsor (for business-impacting issues).
- **Status Reporting**: Use a single source of truth (project README or release doc) with templated weekly status updates and incident communications.

---

## Process Documents

Each document below provides detailed guidance, checklists, templates, and best practices for a specific phase or aspect of project management:

- **[Project Management Overview](./octoacme-project-management-overview.md)** — Introduction to OctoAcme's approach, principles, core roles, and key artifacts.
- **[Project Initiation Guide](./octoacme-project-initiation.md)** — Steps to validate business need, align stakeholders, and create a Project One-pager.
- **[Project Planning](./octoacme-project-planning.md)** — How to break work into shippable increments, estimate scope, define DoD, and manage dependencies.
- **[Execution & Tracking](./octoacme-execution-and-tracking.md)** — Day-to-day workflows, team rhythm, quality & testing practices, and blocker escalation.
- **[Risk Management & Communication](./octoacme-risks-and-communication.md)** — Risk register maintenance, stakeholder communication templates, and escalation paths.
- **[Release & Deployment Guide](./octoacme-release-and-deployment.md)** — Release types, pre-release requirements, deployment checklists, and rollback playbooks.
- **[Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md)** — How to run retrospectives, track action items, and build a continuous improvement culture.
- **[Roles & Personas](./octoacme-roles-and-personas.md)** — Detailed descriptions of Developer, Product Manager, and Project Manager personas, responsibilities, and communication patterns.

---

## How to Use This Documentation

### For Project Teams
1. Start with the [Project Management Overview](./octoacme-project-management-overview.md) to understand OctoAcme's approach.
2. Follow the phase-specific documents as your project progresses (Initiation → Planning → Execution → Release → Retrospective).
3. Use the templates and checklists provided in each document to standardize your processes.
4. Keep your project's charter, risk register, and status documents in your project repository.

### For Copilot Spaces
To ground Copilot Spaces in OctoAcme's processes for context-specific assistance:
1. Add process-specific documents to `.copilot/` in your project repository.
2. Link to relevant sections from this README to ensure Copilot has the right context.
3. Use [Roles & Personas](./octoacme-roles-and-personas.md) to set persona prompts for role-specific guidance.

### For Continuous Improvement
- When you identify gaps, process improvements, or best practices, use the [Add Content to Project Management Process Docs](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) issue template to propose updates.
- Keep this README and linked documents updated as OctoAcme's practices evolve.

---

## Key Principles

OctoAcme's approach is grounded in these core principles:

- **Customer-first**: Prioritize customer value and usability in every decision.
- **Iterative delivery**: Deliver small, testable increments rather than big-bang releases.
- **Clear ownership**: Every project has named PM and PdM; every work item has an owner.
- **Data-informed decisions**: Measure impact, track metrics, and iterate based on evidence.
- **Psychological safety**: Encourage feedback, learning, and blameless retrospectives.

---

## Getting Started

- **New to OctoAcme?** Start with the [Project Management Overview](./octoacme-project-management-overview.md).
- **Starting a new project?** Follow the [Project Initiation Guide](./octoacme-project-initiation.md).
- **Managing day-to-day work?** See [Execution & Tracking](./octoacme-execution-and-tracking.md).
- **Preparing for release?** Review the [Release & Deployment Guide](./octoacme-release-and-deployment.md).
- **Running a retrospective?** Check the [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) guide.

---

**Questions or feedback?** Open an issue using the [Add Content to Project Management Process Docs](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) template to suggest updates or clarifications.
