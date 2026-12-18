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

## UX/Design Leads

### Role Summary
UX/Design Leads represent users throughout planning and delivery. They lead research, interaction and visual design, accessibility, usability validation, and design quality reviews.

### Responsibilities
- Lead user research and translate findings into design requirements
- Create interaction and visual designs that meet customer and accessibility needs
- Maintain reusable design patterns and ensure implementation matches the intended experience
- Facilitate design reviews and usability validation
- Identify and communicate design dependencies and risks

### Goals
- Deliver intuitive, accessible, and consistent experiences
- Validate solutions with users before and after delivery
- Reduce rework caused by unclear or inconsistent designs

### Typical Communication
- Discovery sessions and design critiques
- User research summaries and design specifications
- Usability findings and implementation feedback

### Interactions with Existing Roles
- Collaborates with Product Managers on problem framing, prioritization, and validation.
- Works with Developers on feasibility, implementation details, and design reviews.
- Coordinates with Project Managers on design dependencies, milestones, and review timing.

---

## QA/Quality Leads

### Role Summary
QA/Quality Leads define and coordinate the quality strategy across the project lifecycle. They help teams build testability into work and assess release readiness.

### Responsibilities
- Define test strategy, coverage goals, and validation activities
- Identify quality gaps and track defects and risks
- Coordinate exploratory, automated, accessibility, and regression testing
- Advise on release readiness and quality gates
- Share quality trends and lessons learned

### Goals
- Prevent defects and reduce escaped risk
- Provide clear, repeatable evidence of quality
- Improve testability and delivery confidence

### Typical Communication
- Test plans and quality reports
- Defect triage and acceptance discussions
- Release readiness reviews

### Interactions with Existing Roles
- Partners with Developers on testability, defect resolution, and test automation.
- Works with Product Managers to clarify acceptance criteria and assess user impact.
- Keeps Project Managers informed of quality risks, milestones, dependencies, and release decisions.

---

## Release/Deployment Managers

### Role Summary
Release/Deployment Managers coordinate safe, predictable delivery to production and other environments. They ensure operational and stakeholder readiness for releases.

### Responsibilities
- Plan deployments, release windows, approvals, and rollback procedures
- Verify operational readiness, including monitoring and support coverage
- Coordinate release communications and status
- Track release dependencies and unresolved release risks
- Document outcomes and follow-up actions

### Goals
- Deliver changes reliably with minimal disruption
- Make release readiness and rollback expectations explicit
- Improve deployment observability and recovery

### Typical Communication
- Release plans and readiness checklists
- Deployment windows and status updates
- Incident and rollback communications

### Interactions with Existing Roles
- Coordinates with Developers on build, deployment, monitoring, and rollback readiness.
- Works with QA/Quality Leads on test evidence and release gates.
- Aligns with Product Managers on feature timing and stakeholder communication.
- Works with Project Managers to manage schedules, dependencies, and approvals.

---

## Security and Compliance Leads

### Role Summary
Security and Compliance Leads ensure security and regulatory considerations are identified, assessed, and addressed throughout delivery.

### Responsibilities
- Identify security and compliance risks and required controls
- Review threat models, sensitive data handling, and regulatory requirements
- Coordinate remediation and evidence collection
- Advise teams on secure design and implementation practices
- Define escalation and exception paths

### Goals
- Reduce security and compliance exposure
- Make control and evidence requirements clear early
- Enable timely, documented risk decisions

### Typical Communication
- Risk assessments and control reviews
- Security findings and remediation plans
- Compliance evidence and approval updates

### Interactions with Existing Roles
- Advises Developers on secure implementation and remediation.
- Partners with Product Managers on privacy, compliance, and product trade-offs.
- Works with Project Managers to include security milestones, risks, approvals, and escalations in delivery plans.
- Coordinates with QA/Quality Leads on security validation and release gates when required.

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads turn project hypotheses and outcomes into measurable plans. They ensure data is collected reliably and used to assess delivery impact.

### Responsibilities
- Define instrumentation, metrics, and measurement plans
- Establish data quality and reporting requirements
- Produce analyses and communicate findings
- Assess whether outcomes meet success metrics
- Identify measurement gaps and limitations

### Goals
- Provide accurate, timely evidence of outcomes
- Improve decision quality through trusted data
- Connect delivered work to customer and business impact

### Typical Communication
- Measurement plans and dashboards
- Experiment and outcome analysis
- Findings and recommendations

### Interactions with Existing Roles
- Works with Product Managers to define, monitor, and interpret success metrics.
- Coordinates with Developers on instrumentation, event definitions, and data quality.
- Helps Project Managers plan analysis work and account for measurement dependencies.
- Shares findings with UX/Design Leads and Customer Success/Support Leads to inform further validation and feedback.

---

## Customer Success/Support Leads

### Role Summary
Customer Success/Support Leads represent customer adoption and support needs. They synthesize feedback, prepare the support organization, and communicate customer impact.

### Responsibilities
- Gather and prioritize customer feedback and recurring support themes
- Identify customer, adoption, and support readiness risks
- Prepare support documentation, escalation paths, and known-issue communication
- Validate usability and supportability with users and support teams
- Track post-release feedback and outcomes

### Goals
- Improve customer adoption and supportability
- Surface customer risk before and after release
- Reduce avoidable support demand and escalation

### Typical Communication
- Customer feedback summaries and support readiness reviews
- Known-issue and launch communications
- Post-release adoption and support reports

### Interactions with Existing Roles
- Provides customer insights and support needs to Product Managers.
- Shares implementation and release information with customers in coordination with Developers and Release/Deployment Managers.
- Alerts Project Managers to launch dependencies, communication needs, and unresolved support risks.
- Partners with UX/Design Leads on usability and with QA/Quality Leads on customer-impact scenarios.

---

## Decision Ownership and Escalation

The following boundaries clarify who makes or approves key decisions and where unresolved issues should be escalated. Product and Project Managers retain overall product and delivery accountability, respectively; the additional personas own the specialist decisions within their scope.

| Persona | Decision ownership | Escalate to |
| --- | --- | --- |
| UX/Design Lead | Owns interaction, visual, accessibility, and usability decisions within approved scope and constraints. | Product Manager for scope or priority trade-offs; Project Manager for schedule or cross-team dependency impacts. |
| QA/Quality Lead | Owns test strategy, quality evidence, and recommendations for release readiness. | Project Manager for milestone or release decisions; Product Manager for accepted risk or scope trade-offs. |
| Release/Deployment Manager | Owns deployment execution, readiness checks, rollback procedures, and release status within the approved plan. | Project Manager for scheduling or approval conflicts; Product Manager for feature timing or stakeholder impact. |
| Security and Compliance Lead | Owns security and compliance risk findings, required controls, and remediation recommendations. | Product Manager for product trade-offs; Project Manager for delivery risk and timeline impacts; accountable leadership for accepted high-risk exceptions. |
| Data/Analytics Lead | Owns metric definitions, instrumentation requirements, data quality standards, and analysis interpretation. | Product Manager for success-criterion or outcome decisions; Project Manager for measurement schedule and dependencies. |
| Customer Success/Support Lead | Owns customer-impact assessment, support readiness recommendations, and customer feedback synthesis. | Product Manager for roadmap or scope changes; Project Manager for launch, communication, or support dependencies. |

Shared decisions should be recorded in project decision logs, with the accountable owner named and contributors and approvers identified. Material risk, unresolved cross-team dependencies, or decisions that exceed a role's authority should be escalated through the Project Manager and Product Manager as applicable.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Use the interaction sections to clarify collaboration, handoffs, decision ownership, and escalation paths.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

