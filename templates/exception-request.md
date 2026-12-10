# Governance Exception Request

> Exceptions are temporary, narrow, and revocable. Submit one request per requirement or tightly related set of requirements.

## Request

| Field | Value |
|---|---|
| Exception ID | [ID] |
| Agent / environment / scope | [Value] |
| Requestor | [Name / role] |
| Business owner | [Name / role] |
| Risk tier | [Tier] |
| Date requested | [YYYY-MM-DD] |
| Requested start | [YYYY-MM-DD] |
| Mandatory expiry | [YYYY-MM-DD] |

## Requirement and justification

**Policy/control not met (quote exact requirement):** [Text]

**Why compliance is not currently possible:** [Text]

**Business impact if denied:** [Text]

**Alternatives considered and why rejected:** [Text]

**Why the requested duration is the minimum necessary:** [Text]

## Scope

| Item | Detail |
|---|---|
| Users/audience | [Text] |
| Data/classification | [Text] |
| Channels | [Text] |
| Connectors/actions/endpoints | [Text] |
| Environments/regions | [Text] |
| Identities/connections | [Text] |
| Business process | [Text] |

Anything not listed is out of scope.

## Risk and compensating controls

**Risk statement:** Because [cause], [event] could occur, resulting in [impact].

| Control type | Control | Owner | Evidence/monitoring |
|---|---|---|---|
| Preventive | [Text] | [Name] | [Link/metric] |
| Detective | [Text] | [Name] | [Link/metric] |
| Corrective | [Text] | [Name] | [Link/runbook] |

**Residual risk:** [Critical/High/Medium/Low + explanation]

## Monitoring and revocation

- [ ] Monitoring frequency and owner are defined.
- [ ] Security/privacy/operations alerts are routed.
- [ ] The capability can be disabled quickly.
- [ ] A breach of scope or control revokes the exception.
- [ ] An incident or material change triggers immediate reassessment.
- [ ] Expiry is automated or tracked with advance notice.

**Revocation triggers:** [Text]

## Remediation plan

| Milestone | Owner | Due date | Evidence |
|---|---|---|---|
| [Text] | [Name] | [Date] | [Link] |

## Decision

- [ ] Approved
- [ ] Approved with additional conditions
- [ ] Deferred
- [ ] Rejected

**Decision rationale and conditions:** [Text]

| Approver | Role | Decision | Date |
|---|---|---|---|
| [Name] | Business/risk owner | [ ] | [ ] |
| [Name] | Security/privacy/compliance as required | [ ] | [ ] |
| [Name] | Platform/governance owner | [ ] | [ ] |

## Closure

- [ ] Requirement is now met and exception closed.
- [ ] Agent/capability was disabled or retired.
- [ ] Renewal was independently reviewed before expiry.

**Closure date, evidence, and reviewer:** [Text]
