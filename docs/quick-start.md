# Quick Start

Use this guide to establish a minimum viable governance process with review effort proportional to risk.

## 1. Establish the baseline

During initial setup, agree on:

- which agents must enter the process;
- the four risk tiers and who can approve each tier;
- prohibited use cases and data classes;
- approved environments, channels, connectors, and knowledge-source patterns;
- the minimum evidence for each decision gate;
- the owner of the production inventory; and
- the review cadence for production agents.

The four tiers referenced here are the starter kit's proposed triage model, not Microsoft product classifications. Map them to your organization's existing risk method if one exists.

Do not begin with dozens of controls. Begin with clear ownership, visibility, risk classification, and enforceable release gates.

## 2. Assign roles

At minimum, name:

- business owner;
- technical owner or lead maker;
- platform administrator;
- data owner(s);
- security/privacy/compliance reviewers appropriate to risk; and
- operations/support owner.

Use [Operating model and RACI](operating-model-and-raci.md) to define accountability.

## 3. Process one agent

For the first candidate:

1. Complete [Agent intake checklist](../templates/agent-intake-checklist.md).
2. Complete [Risk assessment](../templates/risk-assessment.md).
3. Assign the highest applicable risk tier.
4. Document the design with [Reference architecture](reference-architecture.md).
5. Verify the [Environment strategy](environment-strategy.md).
6. Review [Security and DLP](security-and-dlp.md).
7. Define build, test, release, rollback, and retirement using [Agent lifecycle management](agent-lifecycle-management.md).
8. Complete [Production readiness checklist](../templates/production-readiness-checklist.md).
9. Record the approval in [Governance review template](../templates/governance-review-template.md).
10. Add the production record to [agent-inventory.csv](../templates/agent-inventory.csv).
11. Start the monitoring cadence in [Monitoring and analytics](monitoring-and-analytics.md).

The fictional [sample agent](../examples/sample-agent-governance.md) shows the completed flow.

## 4. Apply tier-based review

| Control area | Tier 0 | Tier 1 | Tier 2 | Tier 3 |
|---|---:|---:|---:|---:|
| Named business and technical owner | Maker | Required | Required | Required |
| Formal data-owner approval | If real data | As needed | Required | Required |
| Security review | Maker checklist | Standard | Formal | Independent/enhanced |
| Privacy/compliance review | If triggered | If triggered | Required when applicable | Required |
| Human approval for consequential action | N/A | Risk-based | Usually required | Required unless an approved alternative control addresses the risk |
| Separate production environment | No production | Recommended | Required | Required |
| Controlled deployment | Optional | Recommended | Required | Required with separation of duties |
| UAT evidence | Prototype notes | Required | Required | Required plus independent assurance |
| Operations runbook | No | Lightweight | Required | Required with on-call/escalation |
| Recertification | At expiry | Annual | Semiannual | Quarterly or risk-defined |

These are recommended defaults. An organization may set stricter controls.

## 5. Define the minimum production packet

A release packet should contain:

- approved intake and risk tier;
- current architecture and data-flow diagram;
- inventory of knowledge sources, actions, connectors, identities, and channels;
- DLP and access evidence;
- functional, permission, safety, and adversarial test results;
- UAT sign-off;
- known limitations and user-facing disclosures;
- support, incident, monitoring, capacity, and cost plan;
- deployment, validation, rollback, and retirement plans; and
- dated approvals with conditions and expiry.

## 6. Set a governance review cadence

For organizations using a monthly forum, a suggested 45-minute agenda is:

1. New Tier 2/3 proposals and blocked decisions — 15 minutes
2. Production incidents, exceptions, and policy violations — 10 minutes
3. Quality, adoption, cost, and stale-content signals — 10 minutes
4. Recertification and retirement decisions — 5 minutes
5. Control or template improvements — 5 minutes

Publish decisions and owners, not meeting transcripts containing sensitive detail.

## 7. Improve after the pilot

After the pilot or initial operating period:

- measure review lead time and rework;
- identify controls that can be automated;
- tune risk questions that did not differentiate decisions;
- integrate inventory with your CoE or service catalog;
- create approved patterns for common data sources and actions;
- train makers on recurring findings; and
- revise this kit through your own change-control process.

## Guardrail

A completed template is not proof that a control works. Approvers should inspect configuration, evidence, and test results. Revalidate whenever the agent's audience, channels, data, actions, autonomy, model behavior, or business impact materially changes.
