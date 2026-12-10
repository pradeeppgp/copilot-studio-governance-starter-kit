# Governance Framework

## Purpose

This framework offers a repeatable way to enable valuable Copilot Studio agents while managing security, privacy, compliance, quality, operational, financial, and reputational risk.

It applies to the full lifecycle: idea, intake, design, build, test, release, operation, material change, and retirement.

## Principles

1. **Accountability cannot be delegated to the model.** A named human owner remains accountable for purpose, data, behavior, and outcomes.
2. **Risk follows capability and context.** Broader audiences, sensitive data, write actions, external exposure, and consequential decisions increase control needs.
3. **Least privilege applies to makers, agents, users, data, and actions.**
4. **Evidence beats assertion.** Approval depends on inspected configuration and test evidence, not completed checkboxes alone.
5. **Separate experimentation from production.** Prototypes expire unless deliberately promoted through a governed path.
6. **Prefer reversible designs.** High-impact actions should be bounded, validated, logged, and often human-approved.
7. **Treat knowledge as a product dependency.** Source ownership, permissions, freshness, and quality directly affect agent behavior.
8. **Govern continuously.** A release approval should be time-bound and reconsidered after material change.
9. **Design for transparency.** Users should understand the agent's purpose, limitations, data use, and escalation path.
10. **Retire deliberately.** Remove channels, access, connections, data, and ownership—not only the agent record.

## Scope

Include an agent when any of the following is true:

- it is published beyond the maker;
- it uses organizational data or authenticated connections;
- it calls an action, connector, flow, plugin, API, or tool;
- it is embedded in a business process or user-facing channel;
- it creates or influences decisions, records, communications, or transactions; or
- it incurs shared capacity, licensing, or operational cost.

Tier 0 prototypes still require a time limit, acceptable-use boundary, and prohibition on production or sensitive data unless explicitly approved.

## Five pillars and control objectives

### 1. Ownership and accountability

Control objectives:

- A business owner approves purpose and outcome.
- A technical owner maintains design and configuration.
- Data owners approve data use.
- An operations owner supports the released service.
- Decision rights and separation of duties are documented.
- Ownership is recertified; orphaned agents are suspended or retired.

Evidence examples: RACI, inventory record, owner attestations, support rota, approval record.

### 2. Security and data access

Control objectives:

- User, maker, service, and system identities are authenticated and authorized.
- Knowledge and action access follows least privilege.
- Applicable Power Platform data policies are identified and tested for the environments, connectors, channels, and agent capabilities in scope.
- Sensitive data, secrets, and personal data are handled under approved policy.
- External channels and anonymous access receive explicit review.
- Prompt injection, over-permission, harmful output, and action abuse are tested.

Evidence examples: data flow, access matrix, DLP mapping, connection inventory, threat assessment, security test results.

### 3. Environment and lifecycle

Control objectives:

- Development, testing, and production occur in approved environments.
- Production components are solution-aware where supported and deploy through a controlled pipeline.
- Environment variables, connection references, secrets, and owners are handled safely per stage.
- Source control, versioning, peer review, release notes, validation, and rollback are defined.
- Material changes trigger reassessment.

Evidence examples: environment map, repository/solution record, pipeline log, release packet, rollback test.

### 4. Monitoring and quality

Control objectives:

- Success and risk indicators are defined before release.
- Teams monitor business value, quality, safety, reliability, adoption, and cost.
- Alerts and incident thresholds have owners.
- Feedback and conversations are reviewed only under approved access and retention rules.
- Content freshness and action health are monitored.

Evidence examples: KPI definition, dashboard, alert rules, incident tickets, quality sample, cost review.

### 5. Compliance and continuous improvement

Control objectives:

- Applicable legal, privacy, records, accessibility, model-risk, and industry obligations are identified.
- Required notices, consent, retention, and subject-rights processes are implemented.
- Exceptions are time-bound, owned, and reviewed.
- Incidents and near misses feed back into controls, patterns, and training.
- Periodic review confirms purpose, tier, ownership, access, and continuing value.

Evidence examples: compliance decision, privacy assessment, exception register, lessons learned, recertification record.

## Risk classification

The following scoring and override method is a proposed governance triage model for this kit. It is not a Microsoft risk classification, a compliance determination, or a statistically calibrated quantitative model. Organizations should map it to their own risk taxonomy and decision authority.

### Scoring dimensions

Score each dimension 0–3 and apply the override rules below.

| Dimension | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| Data | Public/synthetic | Internal low sensitivity | Confidential/personal | Highly sensitive/regulated/secrets |
| Actions | None | Read-only | Bounded write or workflow | Irreversible/high-impact/privileged |
| Audience | Maker only | Small internal group | Broad workforce/partners | Public/customers/vulnerable users |
| Business impact | Demonstration | Convenience | Process dependency | Safety, rights, financial, employment, legal or material decision |
| Autonomy | No execution | Suggests only | Executes bounded steps with confirmation | Executes consequential steps without timely human review |
| External exposure | Isolated | Approved internal channel | Partner/external authenticated | Anonymous/public or cross-tenant |

Suggested starting tier by highest dimension:

- maximum 0 → Tier 0;
- maximum 1 → Tier 1;
- maximum 2 → Tier 2;
- any 3 → Tier 3.

### Suggested override rules

In this starter-kit model, assign at least Tier 2 when the agent:

- writes to a system of record;
- uses confidential or personal data;
- is depended on for a business process;
- uses custom APIs or elevated service identities; or
- is available to partners or a broad workforce audience.

In this starter-kit model, assign Tier 3 when the agent:

- makes or executes high-impact decisions;
- handles highly sensitive or regulated data;
- can change identity, access, money, safety, legal rights, employment, or benefits;
- is anonymous/public and can invoke actions; or
- has substantial autonomy with limited human intervention.

A reviewer can increase a tier based on context. Lowering a calculated tier requires written justification and approval by the risk owner.

## Decision gates

### Gate 1 — Intake

Decision options: proceed, proceed with discovery conditions, revise, reject.

Questions:

- Is the problem suitable for an agent?
- Is the business value measurable?
- Are owner, audience, data, channels, and actions known?
- Is there a prohibited-use or duplicate-solution concern?
- What is the preliminary tier?

### Gate 2 — Design and risk

Decision options: approve design, approve with conditions, redesign, reject.

Questions:

- Are trust boundaries and data flows complete?
- Are authentication, authorization, DLP, and least privilege adequate?
- Are knowledge sources authoritative and permission-trimmed?
- Are actions bounded, validated, observable, and reversible?
- Is the test and operations plan proportional to risk?

### Gate 3 — Production readiness

Decision options: approve release, conditional release, defer, reject.

Questions:

- Did required tests pass with traceable evidence?
- Are support, incidents, monitoring, capacity, and cost covered?
- Is deployment repeatable and rollback feasible?
- Are user disclosures and escalation paths ready?
- Are all approval conditions closed or explicitly accepted?

### Gate 4 — Periodic review

Decision options: continue, remediate, restrict, re-tier, suspend, retire.

Triggers:

- scheduled recertification;
- owner or data-source change;
- new channel, action, connector, or audience;
- material prompt/model/orchestration change;
- security, privacy, compliance, quality, or cost incident;
- persistent low value or stale content.

## Policy exceptions

An exception must include:

- the exact requirement not met;
- business justification and rejected alternatives;
- affected agents, environments, data, actions, and users;
- risk owner and residual-risk statement;
- compensating controls;
- start date, expiry date, and remediation owner;
- monitoring conditions and revocation triggers; and
- required approvers.

Use [Exception request](../templates/exception-request.md). Exceptions must not become permanent policy by neglect.

## Recommended prohibited baseline

Unless your organization explicitly approves otherwise, do not:

- publish an ownerless agent;
- use production secrets in prompts, topics, variables, or source control;
- bypass source-system authorization with a broadly privileged shared identity;
- connect unapproved business and nonbusiness services in violation of DLP;
- allow consequential or irreversible actions without validation and appropriate human control;
- use production conversations for ad hoc review without privacy, access, and retention controls;
- claim an agent is authoritative when sources are incomplete or stale;
- move an experimental agent directly to production; or
- keep a production agent after ownership, purpose, or support ends.

## Success measures for the governance program

Track:

- percentage of production agents with current owner and tier;
- review lead time and percentage returned for missing evidence;
- percentage deployed through the approved lifecycle;
- access and owner recertification completion;
- policy violations, incidents, and exception age;
- agents with defined quality, reliability, and cost KPIs;
- stale, unused, duplicate, or orphaned agents retired; and
- maker satisfaction with clarity and turnaround.

A useful governance program should reduce unmanaged risk while shortening the path for well-designed, repeatable patterns.
