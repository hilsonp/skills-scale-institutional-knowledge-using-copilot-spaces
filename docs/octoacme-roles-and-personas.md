# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Scrum Master / Delivery Facilitator

### Role Summary
Scrum Masters and Delivery Facilitators help delivery teams maintain a sustainable pace, inspect progress, and remove impediments. They improve team flow and reinforce agreed ways of working without taking ownership of Product decisions or delivery commitments.

### Responsibilities
- Facilitate sprint planning, standups, reviews, and retrospectives
- Remove or escalate team-level impediments and cross-team blockers
- Coach teams on backlog readiness, WIP limits, and continuous improvement
- Make delivery risks and capacity constraints visible to the Project Manager

### Goals
- Improve predictability and team flow
- Reduce avoidable delays and recurring process friction
- Create psychological safety and effective collaboration

### Typical Communication
- Daily team ceremonies and delivery check-ins
- Weekly coordination with the Project Manager
- Retrospectives and visible improvement actions

### Interactions with Existing Roles
- Partners with the **Project Manager** on delivery risks, dependencies, and planning constraints.
- Works with **Developers** to identify impediments and improve technical flow.
- Supports the **Product Manager** by helping teams refine a ready, prioritized backlog, but does not set product priority.
- Coordinates with **QA/Testing** and **Stakeholders** when process changes or decisions affect delivery commitments.

---

## UX Designer / User Researcher

### Role Summary
UX Designers and User Researchers represent customer needs throughout discovery and delivery. They turn evidence and usability concerns into clear experiences, interaction requirements, and testable hypotheses.

### Responsibilities
- Plan and conduct user research, usability testing, and validation
- Create or review flows, prototypes, and accessibility requirements
- Translate research findings into actionable design and acceptance criteria
- Advocate for usability and consistent interaction patterns

### Goals
- Improve usability and accessibility
- Reduce uncertainty before and during implementation
- Ground product decisions in customer evidence

### Typical Communication
- Research readouts and design reviews
- Weekly alignment with the Product Manager
- Design and implementation discussions with Developers

### Interactions with Existing Roles
- Advises the **Product Manager** on customer needs, design trade-offs, and validation evidence.
- Collaborates with **Developers** on feasibility, implementation details, and acceptance criteria.
- Works with the **Project Manager** to identify research or design dependencies and milestones.
- Includes **Stakeholders** and customers in appropriate reviews while protecting research insights and participant needs.

---

## Release Manager / Deployment Lead

### Role Summary
Release Managers or Deployment Leads coordinate readiness and execution for releases. They provide a clear release decision point and ensure that deployment, verification, rollback, and communication responsibilities are assigned.

### Responsibilities
- Maintain the release checklist and deployment coordination plan
- Confirm release windows, approvals, rollback plans, and support coverage
- Coordinate staging verification and post-deployment checks
- Communicate release status and known issues to delivery and stakeholder groups

### Goals
- Deliver predictable, observable releases
- Reduce deployment risk and recovery time
- Ensure required stakeholders receive timely release information

### Typical Communication
- Pre-release readiness reviews
- Deployment coordination and post-release verification
- Release announcements and rollback escalations

### Interactions with Existing Roles
- Works with **Developers** and the **DevOps / Platform Engineer** on deployability, automation, and verification.
- Confirms acceptance and quality readiness with **QA/Testing**.
- Coordinates timing and communications with the **Project Manager**, **Product Manager**, and **Stakeholders**.
- Escalates failed or critical releases through the project's incident and rollback process.

---

## DevOps / Platform Engineer

### Role Summary
DevOps and Platform Engineers provide reliable CI/CD, environment, infrastructure, and observability capabilities. They help delivery teams treat operational readiness as part of normal product delivery.

### Responsibilities
- Build and maintain automated build, test, deployment, and environment capabilities
- Define infrastructure and service standards
- Improve monitoring, alerting, logging, and capacity signals
- Support troubleshooting and operational risk reduction

### Goals
- Improve delivery speed and repeatability
- Increase service reliability and observability
- Reduce manual operational work

### Typical Communication
- Technical planning and architecture reviews
- CI/CD and deployment readiness checks
- Incident reviews and operational metrics reviews

### Interactions with Existing Roles
- Partners with **Developers** on testability, deployment automation, diagnostics, and production readiness.
- Supports the **Release Manager / Deployment Lead** with environments and automated or rollback procedures.
- Shares reliability risks with the **Project Manager** and recommends priorities to the **Product Manager**.
- Collaborates with **Security** roles on secure infrastructure and compliance controls.

---

## Security Lead / Security Champion

### Role Summary
Security Leads or Security Champions integrate security risk decisions into project delivery. They help teams identify, prioritize, and mitigate threats without becoming the sole owner of every security requirement.

### Responsibilities
- Facilitate threat modeling and security risk reviews
- Define and track security requirements and remediation priorities
- Coordinate security testing and incident escalation
- Advise teams on secure design and safe operational practices

### Goals
- Prevent avoidable security issues
- Shorten remediation and incident response time
- Ensure security risks are visible and owned

### Typical Communication
- Design and threat-model reviews
- Security scan triage and remediation follow-up
- Incident escalation and post-incident review

### Interactions with Existing Roles
- Works with **Developers** and **DevOps / Platform Engineers** on secure implementation and remediation.
- Raises accepted or unresolved risk with the **Project Manager**, **Product Manager**, and appropriate **Stakeholders**.
- Coordinates security validation with **QA/Testing** and release readiness with the **Release Manager**.
- Uses the organization's security incident runbook for security incidents and notifies Security on-call when required.

---

## Support / Customer Success Representative

### Role Summary
Support and Customer Success Representatives represent operational and customer experience needs. They connect field feedback and support trends to product decisions and release adoption.

### Responsibilities
- Communicate customer impact, recurring issues, and support trends
- Prepare or validate customer-facing release communication and known issues
- Coordinate customer-facing validation and adoption activities
- Capture feedback and route actionable requests to Product and Delivery teams

### Goals
- Improve customer confidence and adoption
- Reduce repeated or unresolved customer issues
- Ensure product decisions reflect real customer impact

### Typical Communication
- Weekly support or feedback summaries
- Release readiness and support-readiness reviews
- Triage sessions for high-impact customer issues

### Interactions with Existing Roles
- Sends validated customer problems and feedback to the **Product Manager** for prioritization.
- Gives the **Project Manager** visibility into customer-impacting risks and readiness dependencies.
- Partners with **Developers**, **QA/Testing**, and **UX** roles to reproduce issues and validate fixes.
- Works with **Release Manager / Deployment Lead** and **Stakeholders** on release messaging and customer adoption.

---

## Data / Analytics Owner

### Role Summary
Data and Analytics Owners ensure that projects define measurable outcomes and use reliable evidence. They translate success metrics into instrumentation, analysis plans, and actionable interpretations.

### Responsibilities
- Define data requirements and measurement plans
- Validate instrumentation and metric definitions
- Analyze usage, adoption, and operational outcomes
- Explain findings, limitations, and recommended follow-up

### Goals
- Make success metrics measurable and trustworthy
- Improve evidence-based prioritization and iteration
- Detect unexpected impact after release

### Typical Communication
- Planning reviews for success metrics and instrumentation
- Dashboard reviews and experiment readouts
- Milestone and post-release outcome reviews

### Interactions with Existing Roles
- Works with the **Product Manager** to define success metrics and evaluate outcomes.
- Aligns delivery and reporting milestones with the **Project Manager**.
- Partners with **Developers** and **DevOps / Platform Engineers** on instrumentation, data quality, and observability.
- Presents evidence to **Stakeholders** and identifies follow-up work for the delivery team.

---

## Role Assignment and Accountability

- Personas describe responsibilities, not permanent job titles. One person or team may perform multiple personas on a smaller project.
- Assign a named person or team to each required persona and review overlaps before planning begins.
- When personas share responsibility, the project should identify the decision owner and the handoff or escalation point.
- Responsibility boundaries should be documented in the project plan, especially for release, security, incident response, customer communications, and success metrics.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

