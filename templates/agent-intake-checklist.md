# Agent Intake Checklist

> Copy this file for each proposed agent. Replace bracketed text. Link evidence rather than pasting secrets or sensitive data.

## Request metadata

| Field | Value |
|---|---|
| Agent name | [Name] |
| Request ID | [ID] |
| Date submitted | [YYYY-MM-DD] |
| Business owner | [Name / role] |
| Product owner | [Name / role] |
| Technical owner | [Name / role] |
| Operations owner | [Name / role] |
| Business unit / cost center | [Value] |
| Target date | [YYYY-MM-DD] |
| Requested lifecycle | [Prototype / pilot / production] |

## 1. Problem and value

- [ ] The user problem is stated in one sentence.
- [ ] The reason an agent is preferable to search, workflow, form, or application is documented.
- [ ] Target users and estimated volume are documented.
- [ ] Expected business outcome and baseline are documented.
- [ ] Success and stop/retirement criteria are measurable.
- [ ] Duplicate or overlapping agents were checked.

**Problem statement:** [Text]

**Expected outcome/KPI:** [Text]

**Alternatives considered:** [Text]

## 2. Purpose and behavior

- [ ] In-scope tasks are listed.
- [ ] Out-of-scope and prohibited tasks are listed.
- [ ] The agent's limitations and escalation path are defined.
- [ ] The agent will identify itself appropriately to users.
- [ ] The business owner accepts that generated output can be incomplete or incorrect.

**In scope:** [Text]

**Out of scope:** [Text]

**Escalation:** [Text]

## 3. Audience and channels

| Channel | Audience | Authentication | External/anonymous? | Owner |
|---|---|---|---|---|
| [Teams/web/etc.] | [Group] | [Method] | [Yes/No] | [Name] |

- [ ] User groups and geographies are known.
- [ ] Channel ownership and support are known.
- [ ] External, partner, customer, guest, cross-tenant, or anonymous use is clearly marked.
- [ ] Accessibility, language, and user-notice needs are identified.

## 4. Data and knowledge

| Source/data | Owner | Classification | Personal/regulated? | Runtime permission model | Freshness/retention |
|---|---|---|---|---|---|
| [Source] | [Owner] | [Class] | [Yes/No] | [User/shared/service] | [Value] |

- [ ] Every planned source has an owner.
- [ ] Authoritative sources are distinguished from reference sources.
- [ ] Permission trimming/authorization is understood and will be tested.
- [ ] Sensitive, personal, regulated, or cross-border data is identified.
- [ ] Draft, stale, hidden, or malicious content risks are considered.
- [ ] Conversation, telemetry, and feedback data are included in the inventory.

## 5. Actions, connectors, and integrations

| Action/connector | System | Read/write/execute | Identity | Human approval | Reversible? |
|---|---|---|---|---|---|
| [Name] | [System] | [Type] | [User/service] | [Rule] | [Yes/No] |

- [ ] All connectors, flows, APIs, custom connectors, plugins/tools, and endpoints are listed.
- [ ] Consequential actions and systems of record are identified.
- [ ] Authorization, validation, logging, retry, and rollback needs are identified.
- [ ] No secret will be stored in prompts, topics, variables, or source control.
- [ ] Expected DLP policy and environment are named.

## 6. Preliminary risk

Complete [Risk assessment](risk-assessment.md).

| Dimension | Preliminary score (0–3) | Reason |
|---|---:|---|
| Data | [ ] | [ ] |
| Actions | [ ] | [ ] |
| Audience | [ ] | [ ] |
| Business impact | [ ] | [ ] |
| Autonomy | [ ] | [ ] |
| External exposure | [ ] | [ ] |

**Preliminary tier:** [Tier 0 / 1 / 2 / 3]

**Override applied:** [No / Yes — explain]

## 7. Delivery and operations

- [ ] Development, test/UAT, and production environments are proposed.
- [ ] Solution/source control and release approach are proposed.
- [ ] Test identities and representative users are available.
- [ ] Support team, hours, and escalation are proposed.
- [ ] Capacity, licensing, and cost owner are identified.
- [ ] Required availability/recovery expectations are identified.
- [ ] Proposed recertification and retirement date are identified.

## 8. Required specialist reviews

Mark required, not required, or unknown.

| Review | Status | Trigger/reason | Reviewer |
|---|---|---|---|
| Architecture | [ ] | [ ] | [ ] |
| Platform/CoE | [ ] | [ ] | [ ] |
| Data owner | [ ] | [ ] | [ ] |
| Security | [ ] | [ ] | [ ] |
| Privacy | [ ] | [ ] | [ ] |
| Compliance/legal/records | [ ] | [ ] | [ ] |
| Accessibility | [ ] | [ ] | [ ] |
| Procurement/vendor | [ ] | [ ] | [ ] |
| Brand/communications | [ ] | [ ] | [ ] |

## Intake decision

| Field | Value |
|---|---|
| Decision | [Proceed / Proceed with conditions / Revise / Defer / Reject] |
| Confirmed tier | [Tier] |
| Conditions | [Text] |
| Next gate | [Design and risk / Other] |
| Decision owner | [Name / role] |
| Decision date | [YYYY-MM-DD] |
| Expiry/review date | [YYYY-MM-DD] |

### Intake sign-off

- [ ] Business owner confirms the purpose, value, audience, and funding.
- [ ] Technical owner confirms the initial technical scope.
- [ ] Governance reviewer confirms the tier and required review path.
