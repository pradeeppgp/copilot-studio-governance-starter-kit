# Production Readiness Checklist

> Complete for the exact release candidate. `N/A` requires a reason. A checked box should point to evidence.

## Release metadata

| Field | Value |
|---|---|
| Agent | [Name] |
| Release/version | [Version] |
| Solution/build | [Identifier] |
| Risk tier | [Tier] |
| Target environment | [Name] |
| Target channels | [Channels] |
| Release owner | [Name] |
| Planned release | [YYYY-MM-DD] |
| Evidence folder | [Link] |

## 1. Ownership and approvals

- [ ] Business, technical, data, and operations owners are current.
- [ ] Risk tier and material-change assessment are approved.
- [ ] Architecture, security, privacy/compliance, and data approvals required by tier are complete.
- [ ] UAT is approved by accountable business representatives.
- [ ] Open conditions have owners, dates, and explicit release acceptance.
- [ ] No expired exception is relied upon.

**Evidence:** [Links]

## 2. Purpose, user experience, and transparency

- [ ] Purpose and supported tasks are clear.
- [ ] Out-of-scope requests fail safely or escalate.
- [ ] Users receive appropriate AI/agent disclosure and limitations.
- [ ] Source attribution/citations are used where supported and appropriate.
- [ ] Human assistance and feedback paths work.
- [ ] Accessibility, language, and channel requirements are validated.
- [ ] Legal/privacy/acceptable-use notices are published where required.

**Evidence:** [Links]

## 3. Environment and access

- [ ] Production environment is approved and inventory metadata is complete.
- [ ] Maker, owner, administrator, deployer, support, and user access follow least privilege.
- [ ] Primary and backup owners are identified.
- [ ] Personal development connections are not unintentionally used in production.
- [ ] Access was tested with allowed, restricted, and unauthorized users.
- [ ] Privileged and external access is approved and reviewable.

**Evidence:** [Links]

## 4. Data, knowledge, and privacy

- [ ] All sources and data flows match the approved design.
- [ ] Data owner, classification, residency, purpose, retention, and deletion are documented.
- [ ] Runtime authorization/permission trimming is tested per source.
- [ ] Content is authoritative, current, scoped, and free of secrets.
- [ ] Draft/malicious/stale source risks are addressed.
- [ ] Transcript, telemetry, evaluation, and feedback handling is approved.
- [ ] Required privacy/records assessments are complete.

**Evidence:** [Links]

## 5. Connectors, actions, and DLP

- [ ] Every connector, flow, API, custom connector, action/tool, and endpoint is inventoried.
- [ ] Target DLP/data policies were inspected and tested.
- [ ] Business/nonbusiness and custom-host combinations are approved.
- [ ] Action inputs are validated server-side.
- [ ] Runtime authorization is enforced outside natural-language instructions.
- [ ] Consequential actions require appropriate confirmation/human approval.
- [ ] Actions are idempotent or protected against duplicates.
- [ ] Timeout, retry, partial failure, compensation, and rollback are tested.
- [ ] Action audit includes requestor, target, result, approver, and correlation ID as appropriate.

**Evidence:** [Links]

## 6. Secrets and connection resilience

- [ ] No secrets exist in prompts, topics, variables, files, logs, or source control.
- [ ] Production credentials/connections use the approved ownership model.
- [ ] Credential scope, rotation, revocation, and monitoring are defined.
- [ ] Owner departure and connection failure are tested or covered by runbook.
- [ ] Errors do not disclose secrets or sensitive payloads.

**Evidence:** [Links]

## 7. Testing and evaluation

- [ ] Component, integration, regression, and UAT tests passed.
- [ ] Representative and high-risk scenarios are in the evaluation set.
- [ ] Groundedness, relevance, fallback, and source freshness were evaluated.
- [ ] Permission-boundary tests passed.
- [ ] Direct and indirect prompt-injection tests passed or residual risk was accepted.
- [ ] Harmful, prohibited, ambiguous, and unsupported requests fail safely.
- [ ] Action-abuse/adversarial-parameter tests passed.
- [ ] Performance, volume, and dependency failures were tested proportionally.
- [ ] Failed tests were remediated and retested.

**Evidence:** [Links]

## 8. ALM and release

- [ ] Release is represented in the approved solution/source process.
- [ ] Peer review and version/release notes are complete.
- [ ] Environment variables and connection references are mapped.
- [ ] Dependencies and non-solution-aware components are documented.
- [ ] Deployment identity and separation of duties meet tier requirements.
- [ ] Deployment, smoke-test, validation, and user communication steps are ready.
- [ ] Rollback/disablement is tested and has decision thresholds.
- [ ] Emergency-change process is documented.

**Evidence:** [Links]

## 9. Operations, monitoring, and support

- [ ] Service hours, support queue, runbook, and escalation are published.
- [ ] Business, quality, reliability, safety, adoption, and cost KPIs have owners.
- [ ] Alerts have thresholds, severity, routing, and containment actions.
- [ ] Agent, flow/action, API, and source-system events can be correlated where needed.
- [ ] Incident, security, privacy, and communications processes are integrated.
- [ ] Capacity/licensing owner, estimate, budget, and anomaly thresholds are approved.
- [ ] Content freshness and dependency health are monitored.
- [ ] Recertification date and retirement triggers are set.

**Evidence:** [Links]

## 10. Release blockers

Confirm **none** apply:

- [ ] Missing accountable owner.
- [ ] Unknown data flow, source authorization, connector, action, or identity.
- [ ] Embedded secret or unsupported production connection.
- [ ] Unresolved DLP conflict.
- [ ] Unaccepted critical/high security, privacy, compliance, or safety finding.
- [ ] Consequential action without independent authorization/control.
- [ ] No tested disablement/rollback.
- [ ] No support or incident owner.
- [ ] Release scope differs materially from approved design.

## Decision

| Field | Value |
|---|---|
| Decision | [Approve / Approve with conditions / Defer / Reject] |
| Conditions and deadlines | [Text] |
| Residual risk owner | [Name / role] |
| Release approver(s) | [Names / roles] |
| Decision date | [YYYY-MM-DD] |
| Approval expiry/review date | [YYYY-MM-DD] |
| Production validation owner | [Name] |
| Rollback authority | [Name / role] |

### Post-deployment validation

- [ ] Correct version and target environment confirmed.
- [ ] Connections, variables, owners, channels, and access confirmed.
- [ ] Smoke tests passed.
- [ ] Error, action, quality, capacity, and cost signals are healthy.
- [ ] Support was notified and release evidence stored.
- [ ] Inventory was updated with production version and review date.
