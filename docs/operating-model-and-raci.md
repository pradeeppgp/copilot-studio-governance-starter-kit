# Operating Model and RACI

Governance works when decision rights are explicit and review time is proportional to risk.

## Core roles

| Role | Accountability |
|---|---|
| Business owner | Purpose, funding, value, audience, residual business risk, continuation/retirement |
| Product owner | Requirements, backlog, user experience, limitations, adoption, KPI decisions |
| Technical owner/lead maker | Architecture, configuration, source, tests, release, technical remediation |
| Platform administrator | Environments, roles, DLP, capacity, tenant controls, inventory support |
| Data owner | Authorized purpose, classification, permissions, quality, freshness, retention |
| Security | Threat/control review, security findings, monitoring and incident requirements |
| Privacy/compliance/legal | Applicable obligations, notices, retention, assessments, conditions |
| Operations/support owner | Runbook, alerts, support, incidents, continuity, service communications |
| Release/change manager | Release record, approvals, deployment schedule, change evidence |
| Governance forum/risk owner | Tier interpretation, exceptions, residual-risk acceptance, policy decisions |
| Users/UAT representatives | Validate tasks, usability, limitations, and escalation |

One person may perform several roles for a low-risk agent, but Tier 2/3 decisions should preserve independence between delivery and risk acceptance.

## Sample RACI

R = Responsible, A = Accountable, C = Consulted, I = Informed.

| Activity | Business owner | Product owner | Technical owner | Platform admin | Data owner | Security/privacy | Operations | Governance forum |
|---|---|---|---|---|---|---|---|---|
| Define use case and value | A | R | C | I | C | I | I | I |
| Complete intake | A | R | R | C | C | C | C | I |
| Assign preliminary tier | C | R | R | C | C | C | I | A |
| Approve data use | I | C | C | I | A/R | C | I | I |
| Design architecture | I | C | A/R | C | C | C | C | I |
| Configure environment/DLP | I | I | C | A/R | I | C | I | I |
| Perform tests | I | C | A/R | C | C | C | C | I |
| UAT | A | R | C | I | I | I | C | I |
| Approve production | C | C | R | C | C | C | C | A |
| Deploy | I | I | R | C | I | I | C | I |
| Operate and support | I | C | C | C | I | C | A/R | I |
| Accept exception/residual risk | A | I | C | C | C | C | I | C |
| Recertify/retire | A | R | C | C | C | C | R | I |

Assign exactly one accountable role for each activity. In a small organization, the governance-forum role can be mapped to a named risk owner or other authorized approver rather than a standing committee.

## Governance forum charter

### Purpose

- interpret policy and risk tiers;
- decide Tier 2/3 designs and exceptions;
- resolve cross-functional blockers;
- review incidents, systemic findings, and overdue actions;
- approve reusable patterns and control improvements.

### Membership

Standing representatives:

- platform/CoE;
- security;
- privacy/compliance/legal as applicable;
- architecture;
- operations/service management;
- business/risk leadership.

Invite data owners and delivery teams for their items.

### Decision standard

Every decision records:

- agent and version;
- tier and scope;
- outcome: approve, conditional, defer, reject, suspend, retire;
- reasons and evidence;
- conditions, owners, deadlines, and expiry;
- dissent or residual risk;
- approver(s) and date.

Silence is not approval.

## Intake service levels

Example targets:

| Request | Target initial response | Target decision after complete evidence |
|---|---:|---:|
| Tier 0 registration | 2 business days | Self-service/automated where possible |
| Tier 1 standard pattern | 3 business days | 5 business days |
| Tier 2 review | 5 business days | 10 business days |
| Tier 3 discovery | 5 business days | Milestone plan; no fixed approval promise |
| Exception | 3 business days | Risk-based |

The clock begins when the submission is complete. Publish required evidence and return incomplete requests quickly.

## Separation of duties

For Tier 2/3, avoid having the same person:

- build, approve, and deploy the release;
- own the data and independently attest to its permitted use;
- request an exception and accept its residual risk;
- close a critical security finding without independent verification.

Small teams can use cross-team or manager review rather than creating ceremonial roles.

## Owner continuity

- Require primary and backup technical/operations owners for production.
- Use group-based access and supported non-personal production connections where appropriate.
- Review owner status on transfer, leave, or termination.
- Suspend or restrict agents that become orphaned.
- Include ownership transfer in handoff and retirement checklists.

## Maker enablement

Governance should provide:

- approved starter environments and patterns;
- short decision trees for tiering and DLP;
- office hours and pre-review support;
- examples of strong evidence;
- reusable test cases and action patterns;
- published turnaround targets;
- a clear exception path.

Track recurring review findings and turn them into training or platform automation.
