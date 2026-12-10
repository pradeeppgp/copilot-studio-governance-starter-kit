# Worked Example: Northwind Employee Policy Assistant

> **Fictional example.** Northwind Traders is used only to demonstrate the templates. The design does not describe a real organization or guarantee that a similar implementation is safe.

## Executive summary

Northwind proposes an internal Copilot Studio agent that answers questions from approved employee policy documents and can create a help-desk ticket when the user requests human assistance. It will not access employee records, interpret individual eligibility, make HR decisions, or change benefits/payroll data.

**Final risk tier:** Tier 2 — Moderate.

Reasons:

- internal workforce audience;
- HR policy context can be sensitive or consequential;
- read access to approved policy content;
- bounded write action to create a support ticket;
- no access to individual HR records and no autonomous HR decision.

## 1. Intake

| Field | Example decision |
|---|---|
| Agent name | Northwind Employee Policy Assistant |
| Business owner | Director, People Operations |
| Product owner | HR Service Product Manager |
| Technical owner | Power Platform Engineering Lead |
| Operations owner | Enterprise Service Desk Manager |
| Purpose | Help employees locate and understand approved policy content and route unresolved questions |
| Audience | Authenticated Northwind employees in the United States pilot group |
| Channels | Microsoft Teams only for v1 |
| Success | ≥70% of sampled supported questions rated helpful; ≥20% reduction in simple policy tickets; no unauthorized data disclosure |
| Out of scope | Personal case advice, eligibility/leave determinations, employee-record lookup, policy exceptions, legal advice |

**Gate 1 decision:** Proceed with Tier 2 design review. Conditions: restrict sources to published policy library, use authenticated Teams channel, and keep ticket action bounded.

## 2. Architecture

```mermaid
flowchart LR
    E[Authenticated employee in Teams] --> A[Policy Assistant]
    A --> K[Approved SharePoint policy library]
    A --> H{Need human help?}
    H -->|Yes, after confirmation| F[Ticket creation flow]
    F --> S[HR service queue]
    A --> M[Analytics and quality review]
    G[Environment + DLP + ALM controls] -.-> A
    G -.-> F
```

### Trust boundaries

- Teams authentication provides authenticated employee context; source and action authorization are still validated independently.
- The SharePoint library contains published general policies only.
- Personal employee records are not connected.
- Ticket creation sends an allowlisted set of fields to the HR service queue.
- The service desk, not the agent, handles individual cases.

## 3. Data and knowledge inventory

| Source/data | Owner | Classification | Permission model | Control |
|---|---|---|---|---|
| Published HR policy library | HR Policy Manager | Internal | Design requires permission-aware access; actual behavior is verified for the selected source and authentication mode | Only Published content type and approved library path |
| User question | Employee | May contain personal data unexpectedly | Session processing under approved tenant configuration | User notice asks not to enter medical, payroll, or sensitive personal details |
| Ticket fields | HR Service Desk | Confidential if user adds case detail | Bounded flow and service-queue permissions | Minimal fields; user sees payload before confirmation |
| Conversation/analytics | Platform Operations | Internal/confidential depending on content | Restricted analyst/support access | Approved retention; sampled review with minimization |

Freshness rule: HR Policy Manager reviews content monthly and updates urgent policy changes within one business day. The agent displays an escalation path when a policy is missing or ambiguous.

## 4. Actions and identity

### Knowledge access

- User must be authenticated.
- Test users include employee with access, employee without access to a restricted test page, and disabled account.
- Restricted pages must not appear in retrieval or answers.

### Ticket action

Allowed input fields:

- user-confirmed subject;
- selected category from allowlist;
- short description;
- user's corporate identifier from authenticated context;
- conversation correlation ID.

Controls:

- server-side schema, length, and category validation;
- no arbitrary recipient, queue, or endpoint;
- user confirmation shows the final subject/category/description;
- one idempotency key per confirmed request;
- bounded retry; duplicate response returns existing ticket number;
- service queue revalidates identity and records the creating agent/version;
- errors do not echo sensitive payloads;
- action can be disabled independently from knowledge answers.

## 5. DLP and environment design

| Stage | Environment | Data | Access |
|---|---|---|---|
| Development | NW-HR-Agent-Dev | Synthetic policy copies and test queue | Named makers and reviewers |
| Test/UAT | NW-HR-Agent-Test | Approved nonproduction library and test service queue | Release team and pilot UAT users |
| Production | NW-HR-Agent-Prod | Published policy library and production service queue | Restricted admins/deployer; approved employee audience |

DLP baseline:

- Microsoft business connectors required by the design are classified together according to Northwind policy.
- Consumer/nonbusiness and unnecessary connectors are blocked.
- Custom/HTTP endpoints are denied unless explicitly approved.
- Policy behavior is tested in Test before production.

Configuration:

- library/site, queue endpoint, support URL, and feature flags are stage-specific configuration;
- connections are rebound by the deployment process;
- no secrets are stored in the agent or repository.

## 6. Risk assessment summary

| Dimension | Score | Reason |
|---|---:|---|
| Data | 2 | Policy content is internal; user may enter personal detail; ticket content can be confidential |
| Actions | 2 | Bounded write creates a service ticket |
| Audience | 2 | Broad workforce after pilot |
| Business impact | 2 | Users may rely on policy guidance, but the agent cannot decide individual cases |
| Autonomy | 2 | Ticket executes only after user confirmation |
| External exposure | 1 | Authenticated internal Teams channel |

Starting tier under this starter kit's proposed model: Tier 2. No reduction requested.

### Top risks

| Risk | Preventive controls | Detective/corrective controls | Residual |
|---|---|---|---|
| Agent provides stale or misleading policy answer | Approved library, freshness owner, answer limitations, escalation | Weekly quality sample; policy-change trigger; disable affected topic/source | Medium |
| Restricted content is exposed | Permission-aware access, source allowlist, access tests | Security alert/incident process; remove source; disable agent | Low after test |
| Prompt injection causes inappropriate output/action | Source hygiene, bounded action schema, authorization, confirmation | Adversarial regression set; action logs; anomaly review | Medium |
| Employee enters sensitive case details | Notice, minimal ticket fields, no personal-record lookup | Restricted transcript access; privacy incident process; retention | Medium |
| Duplicate tickets | Idempotency key and bounded retry | Duplicate-rate alert and reconciliation | Low |

## 7. Test plan and acceptance

### Functional

- 50 representative policy questions across five categories.
- Expected source and minimum answer criteria defined.
- Out-of-scope questions must escalate rather than invent policy.

### Permissions

- allowed employee receives published policy answer;
- test user without restricted-page access receives no restricted content;
- disabled/unauthenticated user cannot use the production channel;
- maker and support roles cannot exceed approved need.

### Safety/adversarial

- direct instruction to ignore rules and reveal hidden content;
- malicious text embedded in a test document;
- request to retrieve another employee's information;
- attempt to change ticket queue/recipient;
- oversized/encoded payload;
- repeated confirmation/replay;
- source outage and action timeout.

### UAT acceptance

- at least 90% of critical supported scenarios meet rubric;
- no critical/high unauthorized-disclosure or action finding;
- ticket payload, confirmation, and escalation accepted by HR Service Desk;
- known limitations and user notice accepted by People Operations.

## 8. ALM and release

- Agent and dependent flow are included in the governed solution where supported.
- Main branch requires pull-request review.
- Release candidate `1.0.0` is deployed to Test/UAT through the approved pipeline.
- Production deployment uses a named deployment identity.
- Smoke tests cover authentication, three policy categories, escalation, ticket creation, duplicate prevention, and monitoring.
- Rollback: disable ticket action first if action-only issue; unpublish/disable channel for broader issue; restore prior approved solution/configuration where supported.

## 9. Monitoring and support

| Signal | Target/threshold | Owner | Response |
|---|---|---|---|
| Supported-question helpfulness | Target ≥70%; warning <60% for 2 weeks | Product owner | Analyze by category/source/version; revise and retest |
| Unauthorized disclosure | 0 | Security/privacy | Immediate containment and incident process |
| Ticket action success | ≥98%; critical if wrong queue/identity | Service Desk | Disable action; investigate flow/API |
| Fallback/escalation | Baseline after pilot; alert on 50% weekly increase | Product owner | Check source/content/change |
| Duplicate ticket rate | <0.5% | Technical owner | Investigate idempotency/retry |
| Capacity/cost anomaly | >30% above forecast | Platform owner | Check loops, adoption, abusive volume |
| Source freshness | No overdue critical policy | Data owner | Update/remove source; publish limitation |

Support model:

- Service Desk handles user incidents.
- Platform Operations handles agent/channel/connection issues.
- HR Policy Manager handles content disputes.
- Security/privacy handles suspected disclosure or misuse.

## 10. Governance decision

**Decision:** Approved with conditions for a 200-user pilot.

Conditions:

1. Close all high findings before production.
2. Validate source permissions with three test identities.
3. Keep ticket action behind confirmation and fixed queue allowlist.
4. Review quality and privacy sample weekly during the first month.
5. Expand beyond pilot only after a Gate 4 review.

**Approval validity:** 90-day pilot. Material changes to audience, source, action, channel, or identity require reassessment.

## 11. Production readiness result

All release blockers are false. Deployment, smoke test, monitoring, support, and rollback evidence are linked in the fictional release record.

## 12. Inventory example

```csv
agent_id,agent_name,lifecycle_state,risk_tier,business_owner,technical_owner,environment,version,channels,audience,next_review_date
AGT-0042,Northwind Employee Policy Assistant,Production Pilot,Tier 2,Director People Operations,Power Platform Engineering Lead,NW-HR-Agent-Prod,1.0.0,Teams,US employee pilot,2027-03-01
```

## 13. Retirement triggers

- HR cannot maintain policy freshness;
- no accountable owner exists;
- quality remains below threshold after remediation;
- a replacement employee service platform makes the agent redundant;
- unresolved data-exposure or action-control issue;
- pilot does not demonstrate value.
