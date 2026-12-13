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
Release Managers coordinate release readiness, deployment activities, rollback planning, and release communications. They help teams move approved changes to production predictably and with clear ownership.

### Responsibilities
- Coordinate release windows and approvals
- Track deployment dependencies and readiness across teams
- Maintain release notes and confirm post-release verification
- Ensure rollback or mitigation plans are available
- Communicate release status and impacts to stakeholders

### Goals
- Reduce deployment risk and operational surprises
- Maintain consistent, auditable release practices
- Provide clear release ownership and communication

### Typical Communication
- Release readiness reviews
- Deployment and rollback plans
- Stakeholder and support announcements

### Interactions with Existing Roles
- Partners with Project Managers on schedules, dependencies, and risks
- Coordinates with Developers on deployment requirements and readiness
- Aligns with QA/Testing on quality sign-off and smoke-test results
- Works with Product Managers on the release scope and customer impact
- Provides launch and incident information to Stakeholders and Support Leads

---

## QA / Test Leads

### Role Summary
QA / Test Leads define and coordinate the quality strategy for a project. They make test coverage, quality gates, and acceptance evidence visible throughout delivery.

### Responsibilities
- Define unit, integration, end-to-end, and manual test approaches
- Coordinate acceptance and release-readiness testing
- Identify and track quality risks and defects
- Define measurable quality gates for major milestones
- Support testability reviews and defect triage

### Goals
- Prevent defects from reaching production
- Provide objective evidence that acceptance criteria are met
- Improve test coverage and feedback speed

### Typical Communication
- Test-plan reviews and quality-risk updates
- Defect triage and acceptance discussions
- Release-readiness reports

### Interactions with Existing Roles
- Works with Developers on testability, automated coverage, and defect resolution
- Partners with Product Managers to clarify acceptance criteria and customer impact
- Coordinates with Project Managers on quality status and release blockers
- Provides quality evidence to Release Managers before deployment
- Collaborates with UX / Product Designers on accessibility and interaction acceptance

---

## UX / Product Designers

### Role Summary
UX / Product Designers translate customer and business needs into usable, accessible product experiences. They clarify interaction decisions and validate designs through team and user feedback.

### Responsibilities
- Research and frame user needs and usability constraints
- Create flows, prototypes, and interaction specifications
- Maintain alignment with design systems and accessibility standards
- Facilitate design reviews and usability validation
- Document interaction expectations for implementation and testing

### Goals
- Improve usability, accessibility, and customer value
- Reduce rework caused by unclear or late design decisions
- Create a consistent product experience

### Typical Communication
- Design critiques and usability reviews
- Prototype demonstrations
- Acceptance criteria and interaction specifications

### Interactions with Existing Roles
- Partners with Product Managers to define problems, outcomes, and priorities
- Works with Developers on feasibility, implementation details, and technical constraints
- Collaborates with QA / Test Leads on accessibility and interaction acceptance
- Supplies customer and usability context to Project Managers for planning and risk decisions

---

## Security / Compliance Leads

### Role Summary
Security / Compliance Leads define and review security, privacy, and compliance obligations. They help teams identify risks early and ensure required controls are represented in plans and releases.

### Responsibilities
- Define security and compliance requirements
- Review threat models, sensitive features, and third-party dependencies
- Coordinate security findings and remediation
- Support security incident and audit follow-up
- Confirm required controls are ready before release

### Goals
- Reduce security and compliance exposure
- Embed appropriate controls into delivery work
- Improve response to vulnerabilities and incidents

### Typical Communication
- Security and compliance reviews
- Risk assessments and remediation updates
- Incident and audit communications

### Interactions with Existing Roles
- Advises Product Managers on security trade-offs and compliance requirements
- Works with Developers to define controls and resolve findings
- Supports Project Managers with gated work, risks, and escalations
- Coordinates with QA / Test Leads on security test coverage
- Partners with Release Managers on release approvals and risk mitigation
- Coordinates with Operations / SRE Leads during security incidents

---

## Operations / SRE Leads

### Role Summary
Operations / SRE Leads represent production reliability and operational readiness. They ensure services have monitoring, support processes, recovery plans, and clear incident ownership.

### Responsibilities
- Define reliability, monitoring, capacity, and performance requirements
- Review operational readiness and runbooks
- Coordinate production incidents and root-cause follow-up
- Improve observability and recovery practices
- Maintain escalation paths for production impact

### Goals
- Improve service availability and reliability
- Reduce mean time to detect and recover from incidents
- Ensure operations are considered during planning and release

### Typical Communication
- Operational readiness reviews
- Incident updates and retrospectives
- Monitoring and capacity reports

### Interactions with Existing Roles
- Partners with Developers on observability, runbooks, and resilient design
- Works with QA / Test Leads on production-like testing and failure scenarios
- Coordinates with Project Managers on operational dependencies and risks
- Supports Release Managers with deployment verification and rollback readiness
- Collaborates with Customer Support / Support Leads during customer-impacting incidents

---

## Customer Support / Support Leads

### Role Summary
Customer Support / Support Leads represent customer impact and operational support needs. They surface recurring issues, prepare support teams for changes, and help route feedback and incidents.

### Responsibilities
- Collect and summarize customer issues and recurring patterns
- Prepare support documentation and communication plans
- Coordinate post-release feedback and escalation
- Help prioritize customer-impacting fixes
- Support incident communications and status updates

### Goals
- Improve customer confidence and support readiness
- Reduce unresolved or repeated customer issues
- Turn customer feedback into actionable product information

### Typical Communication
- Support readiness reviews
- Incident updates and customer-impact summaries
- Release and known-issue communications

### Interactions with Existing Roles
- Works with Product Managers to communicate customer needs and validate prioritization
- Keeps Project Managers informed of stakeholder impact and escalation
- Partners with Release Managers on launch communications and known issues
- Coordinates with Operations / SRE Leads during customer-impacting incidents
- Shares customer evidence with Developers and QA / Test Leads for diagnosis and verification

---

## Business Analysts / Process Leads

### Role Summary
Business Analysts / Process Leads clarify requirements, process impacts, and cross-stakeholder decisions. They help convert business needs into consistent, actionable project inputs.

### Responsibilities
- Refine requirements and process impacts
- Facilitate alignment among business stakeholders
- Trace decisions to outcomes and acceptance criteria
- Identify operational changes required for delivery
- Maintain decision, dependency, and requirement traceability

### Goals
- Improve requirement clarity and stakeholder alignment
- Reduce ambiguity and rework
- Ensure process and operational impacts are included in delivery plans

### Typical Communication
- Requirements and process workshops
- Stakeholder decision summaries
- Traceability and dependency updates

### Interactions with Existing Roles
- Partners with Product Managers on scope, requirements, and success metrics
- Supports Project Managers by identifying dependencies, decisions, and stakeholder actions
- Works with Developers to clarify requirements and operational constraints
- Coordinates with UX / Product Designers on process flows and user interactions
- Provides operational context to Operations / SRE Leads and Customer Support / Support Leads

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

