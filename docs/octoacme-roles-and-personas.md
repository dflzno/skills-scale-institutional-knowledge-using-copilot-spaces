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

## Release Managers

### Role Summary
Release Managers coordinate release readiness and ensure deployments are planned, approved, and communicated consistently.

### Responsibilities
- Maintain the release plan and coordinate deployment windows
- Verify that acceptance criteria, approvals, and rollback plans are complete
- Coordinate go/no-go decisions with delivery and operations teams
- Track release dependencies and communicate status to stakeholders

### Goals
- Deliver releases safely and with minimal disruption
- Make release readiness and ownership visible
- Provide consistent release and rollback communication

### Typical Communication
- Release planning and go/no-go meetings
- Release calendars, readiness checklists, and stakeholder announcements
- Coordination with Project Managers on milestones and communications

### Interactions with Existing Roles
- With Product Managers, confirms release scope, timing, and customer impact.
- With Project Managers, aligns release milestones, dependencies, risks, and updates.
- With Developers, validates implementation, documentation, and rollback readiness.
- With QA and Operations roles, resolves outstanding quality, security, or operational concerns.

---

## QA/Quality Engineers

### Role Summary
QA/Quality Engineers establish and execute the quality strategy needed to validate features against their acceptance criteria.

### Responsibilities
- Define test approaches, environments, and entry and exit criteria
- Execute manual and automated tests for functional and regression coverage
- Identify quality risks, reproduce defects, and track defect resolution
- Report readiness and remaining quality risks before release

### Goals
- Prevent defects from reaching customers
- Improve testability and regression coverage
- Make quality evidence and remaining risk explicit

### Typical Communication
- Test planning and defect triage
- Quality reports and release readiness updates
- Collaboration with Developers and Product Managers on acceptance criteria

### Interactions with Existing Roles
- With Developers, provides test feedback and agrees on reproducible defects and fixes.
- With Product Managers, clarifies acceptance criteria and customer-impact priorities.
- With Project Managers, reports quality milestones, blockers, and release risks.
- With Release Managers, provides quality inputs for release go/no-go decisions.

---

## UX/Design Leads

### Role Summary
UX/Design Leads shape the customer experience through research, interaction design, visual guidance, and design quality reviews.

### Responsibilities
- Lead or synthesize user research and translate findings into design decisions
- Create and maintain prototypes, flows, and design specifications
- Review implementations for usability, accessibility, and consistency
- Identify and communicate design risks and trade-offs

### Goals
- Improve usability, accessibility, and customer value
- Align the delivered experience with validated user needs
- Maintain a consistent, coherent product experience

### Typical Communication
- Discovery, design critiques, and usability reviews
- Prototypes, design specifications, and implementation feedback
- Regular collaboration with Product Managers and Developers

### Interactions with Existing Roles
- With Product Managers, validates problem statements and contributes evidence to prioritization.
- With Developers, resolves feasibility questions and reviews implemented behavior.
- With QA/Support roles, gathers usability findings and prioritizes experience defects.
- With Project Managers, communicates design dependencies and required review milestones.

---

## Security Leads

### Role Summary
Security Leads define security expectations, assess risk, and coordinate remediation and incident response for project work.

### Responsibilities
- Identify threats, security requirements, and controls
- Review vulnerabilities, exceptions, and remediation plans
- Coordinate security validation and incident escalation
- Advise delivery teams on secure design and implementation practices

### Goals
- Reduce security exposure across delivered features
- Ensure security risks are understood and actively managed
- Improve secure delivery and incident readiness

### Typical Communication
- Threat modeling, security reviews, and vulnerability triage
- Risk assessments and incident updates
- Coordination with Developers, Operations, and Project Managers

### Interactions with Existing Roles
- With Developers, advises on secure implementation and remediation.
- With Project Managers, records security risks and escalates unresolved impact or deadlines.
- With Release and Operations roles, establishes security gates and operational response plans.
- With Product Managers, communicates security trade-offs that affect scope or launch decisions.

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads ensure projects define meaningful measures, collect reliable data, and evaluate outcomes after delivery.

### Responsibilities
- Define success metrics and instrumentation requirements
- Develop reporting, dashboards, experimentation, and evaluation plans
- Review data quality and interpret project outcomes
- Recommend metric or product adjustments based on evidence

### Goals
- Make outcomes measurable and comparable
- Increase confidence in prioritization and release decisions
- Surface customer or operational patterns promptly

### Typical Communication
- Metrics planning and dashboard reviews
- Experiment design and post-release evaluations
- Reporting updates with Product and Project Managers

### Interactions with Existing Roles
- With Product Managers, translates outcomes into measurable goals and validates impact.
- With Developers, defines events, data contracts, and instrumentation coverage.
- With Project Managers, aligns reporting milestones and dependencies.
- With UX and Support roles, combines behavioral and customer feedback to assess outcomes.

---

## Operations/Platform Leads

### Role Summary
Operations/Platform Leads maintain the infrastructure and operational practices needed for reliable deployment, observability, and recovery.

### Responsibilities
- Own platform capacity, availability, and deployment readiness
- Define monitoring, alerting, backup, and recovery expectations
- Coordinate operational dependencies and incident response
- Improve infrastructure reliability and delivery automation

### Goals
- Provide stable, observable, and recoverable production services
- Reduce operational risk and deployment cycle time
- Ensure teams follow consistent reliability practices

### Typical Communication
- Operational readiness and capacity reviews
- On-call, monitoring, and incident coordination
- Infrastructure planning with Developers and Project Managers

### Interactions with Existing Roles
- With Developers, aligns service readiness, observability, and incident ownership.
- With Release Managers, prepares environments and supports deployment and rollback execution.
- With Security Leads, implements security controls and operational response procedures.
- With Project Managers, identifies platform dependencies, capacity constraints, and escalations.

---

## Support/Customer Representatives

### Role Summary
Support/Customer Representatives bring customer and operational perspectives into planning, readiness, delivery, and post-release improvement.

### Responsibilities
- Surface recurring customer issues, questions, and adoption risks
- Contribute to release readiness and support content
- Reproduce and report customer-impacting defects
- Relay post-release feedback and emerging trends to delivery teams

### Goals
- Improve customer readiness and service experience
- Reduce resolution time for customer-impacting issues
- Keep delivery decisions connected to real customer needs

### Typical Communication
- Readiness reviews and support planning
- Customer feedback summaries and defect reproduction
- Post-release reviews and recurring issue escalations

### Interactions with Existing Roles
- With Product Managers, supplies customer evidence for priorities and product decisions.
- With Developers and QA, reproduces issues and validates fixes.
- With Project Managers, reports launch readiness, communications, and operational blockers.
- With UX and Analytics roles, connects qualitative feedback with usage and outcome data.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

