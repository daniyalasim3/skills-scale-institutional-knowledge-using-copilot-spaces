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

## Release Managers / DevOps Engineers

### Role Summary
Release Managers and DevOps Engineers coordinate deployment readiness and production rollout. They own release automation, rollback planning, and operational visibility for delivered changes.

### Responsibilities
- Plan release windows and deployment activities
- Maintain deployment pipelines and environment readiness
- Define rollback and recovery procedures
- Monitor production health and release signals
- Coordinate incident response and operational handoffs

### Goals
- Deliver releases safely and predictably
- Minimize deployment risk and recovery time
- Maintain reliable, observable production services

### Typical Communication
- Release planning and go/no-go discussions
- Deployment runbooks and release notes
- Production readiness reviews and incident updates

### Interactions with Existing Roles
- Align release timing, scope, and risks with Project Managers.
- Package validated release candidates with Developers and address deployment defects.
- Confirm release gates and smoke-test evidence with QA/Testing.
- Coordinate rollout support, known issues, and incident readiness with Support/Operations Representatives.
- Surface security and operational risks to the Security Lead and relevant stakeholders.

---

## UX / Product Designers

### Role Summary
UX and Product Designers turn customer and business needs into accessible, usable solutions. They lead user research and interaction design while validating that delivered experiences meet design and usability expectations.

### Responsibilities
- Conduct or synthesize user research
- Create workflows, prototypes, and interaction specifications
- Define accessibility and usability requirements
- Validate designs during implementation and before release
- Communicate customer and design insights to delivery teams

### Goals
- Improve usability, accessibility, and customer satisfaction
- Reduce rework caused by unclear or unvalidated experiences
- Align product decisions with real user needs

### Typical Communication
- Design reviews and usability sessions
- Prototype feedback and annotated specifications
- Acceptance criteria for user-facing behavior

### Interactions with Existing Roles
- Partner with Product Managers to translate outcomes and research into prioritized solutions.
- Collaborate with Developers on feasibility, implementation details, and technical constraints.
- Define and review acceptance expectations with QA/Testing.
- Work with Project Managers to expose design dependencies and approval needs early.
- Share research insights and usability findings with the Data/Analytics Lead to define measurable outcomes.

---

## Security Leads

### Role Summary
Security Leads establish security requirements, identify and prioritize security risks, and guide secure implementation and incident response. They help teams build security into normal delivery decisions rather than treating it as a final gate.

### Responsibilities
- Define security requirements and risk criteria
- Review significant design, dependency, and deployment changes
- Coordinate security validation and remediation
- Guide security incident triage and response
- Communicate security risks and recommended mitigations

### Goals
- Reduce exploitable risk across project delivery
- Improve secure coding and operational practices
- Ensure timely, coordinated response to security issues

### Typical Communication
- Security risk reviews and threat assessments
- Remediation plans and escalation updates
- Incident runbooks and post-incident reviews

### Interactions with Existing Roles
- Partner with Product Managers and Project Managers to scope security work and resolve priority conflicts.
- Advise Developers on secure design and implementation and support timely remediation.
- Coordinate security testing and acceptance evidence with QA/Testing.
- Work with Release Managers / DevOps Engineers on secure deployment and rollback controls.
- Coordinate customer-facing and operational security communications with Support/Operations Representatives and stakeholders.

---

## Support / Operations Representatives

### Role Summary
Support and Operations Representatives represent operational readiness and customer impact across planning and delivery. They ensure support processes, known issues, and incident ownership are understood before and after release.

### Responsibilities
- Prepare support documentation, escalation paths, and operational procedures
- Assess likely customer impact and support volume
- Track known issues and communicate workarounds
- Coordinate troubleshooting and incident communication
- Provide customer feedback to planning and prioritization

### Goals
- Improve operational readiness and supportability
- Reduce time to diagnose and resolve customer issues
- Keep stakeholders informed about customer and operational impact

### Typical Communication
- Readiness reviews and support handoffs
- Customer-impact and incident updates
- Known-issue lists and escalation summaries

### Interactions with Existing Roles
- Work with Project Managers on rollout plans, stakeholder updates, and unresolved operational risks.
- Provide Developers with reproduction details and feedback during troubleshooting and fixes.
- Help Product Managers prioritize fixes and improvements based on customer impact.
- Coordinate release notes and rollout readiness with Release Managers / DevOps Engineers.
- Share incident patterns and quality signals with QA/Testing and the Data/Analytics Lead.

---

## Data / Analytics Leads

### Role Summary
Data and Analytics Leads define how project outcomes will be measured and reported. They ensure teams instrument meaningful signals, validate data quality, and interpret results to guide decisions.

### Responsibilities
- Translate success metrics into measurement plans
- Define required events, reports, and dashboards
- Validate data quality and analytical assumptions
- Analyze outcomes and communicate findings
- Recommend metric or instrumentation improvements

### Goals
- Produce reliable evidence of project outcomes
- Improve decisions through consistent, actionable metrics
- Reduce uncertainty about customer and product impact

### Typical Communication
- Measurement and instrumentation plans
- Dashboard and experiment reviews
- Outcome reports and decision recommendations

### Interactions with Existing Roles
- Partner with Product Managers to define success metrics and evaluate outcomes.
- Coordinate event design and telemetry implementation with Developers.
- Work with UX / Product Designers to validate customer behavior and research hypotheses.
- Provide Project Managers with reporting needed for milestones, risks, and stakeholder updates.
- Coordinate acceptance of analytics behavior with QA/Testing and communicate operational data issues to Support/Operations Representatives.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

