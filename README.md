# Enterprise Copilot Studio Governance Starter Kit

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A practical, tenant-neutral community governance baseline for organizations designing, reviewing, releasing, and operating agents built with Microsoft Copilot Studio.

> **Version 1.0.0** — This starter kit is a community resource, not Microsoft product documentation or legal, security, privacy, or compliance advice. Its pillars, tiers, gates, and control defaults are proposed practices—not Microsoft classifications or product requirements. Tailor them to your organization and validate product behavior against your tenant, licensing, obligations, and current Microsoft documentation.

## Why this repository exists

Enterprise agents can read organizational data, call connectors and APIs, start workflows, and influence business decisions. Governance should therefore be proportional to an agent's data, actions, audience, and impact—not a one-time approval or a blanket ban.

This kit turns that principle into:

- a five-pillar governance framework;
- a four-tier risk model;
- decision gates from intake through retirement;
- environment, security, DLP, ALM, monitoring, and operating guidance;
- reusable intake, risk, readiness, review, and exception templates; and
- a worked fictional example.

## Start here

1. Read the [Quick start](docs/quick-start.md).
2. Adopt or tailor the [Governance framework](docs/governance-framework.md).
3. Define your [Operating model and RACI](docs/operating-model-and-raci.md).
4. Complete the [Agent intake checklist](templates/agent-intake-checklist.md) and [Risk assessment](templates/risk-assessment.md).
5. Design against the [Reference architecture](docs/reference-architecture.md), [Environment strategy](docs/environment-strategy.md), and [Security and DLP guidance](docs/security-and-dlp.md).
6. Move changes through the [Agent lifecycle](docs/agent-lifecycle-management.md).
7. Use the [Production readiness checklist](templates/production-readiness-checklist.md) before release.
8. Record the decision in the [Governance review template](templates/governance-review-template.md).
9. Operate using the [Monitoring and analytics guide](docs/monitoring-and-analytics.md).

## Five governance pillars

| Pillar | Core question | Minimum evidence |
|---|---|---|
| 1. Ownership & accountability | Who owns the outcome, data, operation, and risk? | Named business owner, technical owner, support owner, data owners, RACI |
| 2. Security & data access | What identities, data, connectors, actions, and channels are in scope? | Data classification, least-privilege design, DLP fit, threat assessment |
| 3. Environment & lifecycle | How is the agent built, tested, released, changed, and retired? | Environment path, solution strategy, source control, deployment and rollback plans |
| 4. Monitoring & quality | How do we know the agent is useful, safe, reliable, and affordable? | KPIs, test results, telemetry, alert thresholds, review cadence |
| 5. Compliance & improvement | What obligations apply and how are exceptions, incidents, and learning managed? | Compliance review, retention plan, exception register, incident and improvement process |

## Risk tiers

Risk is assessed from **data sensitivity, action autonomy, audience, business impact, external exposure, and regulatory context**. Use the highest applicable condition.

> The four tiers below are this repository's proposed triage model. Microsoft does not assign these tiers. Replace the names, thresholds, and approval path when your organization's risk method differs.

| Tier | Typical profile | Example | Governance intensity |
|---|---|---|---|
| Tier 0 — Experiment | Isolated prototype, synthetic/public data, no production actions, small maker audience | Prompt or topic proof of concept | Time-boxed sandbox; maker checks; no production publication |
| Tier 1 — Low | Internal information retrieval, approved low-sensitivity sources, read-only, limited audience | IT FAQ agent | Standard intake, owner, DLP, testing, readiness review |
| Tier 2 — Moderate | Business data, multiple sources, workflows or write actions, broader workforce audience | Employee policy assistant with case-routing action | Formal architecture/security/data review, UAT, operations plan, periodic recertification |
| Tier 3 — High | Regulated/sensitive data, external audience, high-impact decisions, financial/identity changes, or substantial autonomy | Customer-facing claims agent that can approve or execute transactions | Executive risk acceptance, independent assurance, strict human control, enhanced monitoring and audit |

A Tier 3 use case may be unsuitable even with controls. Governance review can reject, reduce scope, or require a different architecture.

## Decision gates

```mermaid
flowchart LR
    A[Idea] --> G1{Gate 1: Intake}
    G1 -->|Proceed| B[Design]
    G1 -->|Revise/Reject| A
    B --> G2{Gate 2: Design & Risk}
    G2 -->|Proceed| C[Build & Test]
    G2 -->|Revise| B
    C --> G3{Gate 3: Production Readiness}
    G3 -->|Approve| D[Release]
    G3 -->|Revise| C
    D --> E[Operate & Monitor]
    E --> G4{Gate 4: Periodic Review}
    G4 -->|Continue| E
    G4 -->|Change| B
    G4 -->|Retire| F[Archive & Decommission]
```

| Gate | Decision | Required evidence |
|---|---|---|
| 1. Intake | Is the use case allowed, valuable, owned, and classifiable? | Intake, preliminary tier, owner, data and action summary |
| 2. Design & risk | Is the architecture and control plan proportionate? | Architecture, risk assessment, DLP fit, privacy/security reviews, test plan |
| 3. Production readiness | Can the organization release and support it safely? | Test results, approvals, runbook, monitoring, capacity, deployment and rollback plans |
| 4. Periodic review | Should the agent continue, change tier, or retire? | KPI trend, incidents, access recertification, content freshness, cost, owner attestation |

## Reference architecture

```mermaid
flowchart TB
    U[Users] --> CH[Approved channel]
    CH --> A[Copilot Studio agent]
    A --> ID[Identity & authorization]
    A --> K[Approved knowledge sources]
    A --> AC[Approved actions / connectors]
    K --> SP[SharePoint / Dataverse / other governed data]
    AC --> WF[Power Automate / API / custom connector]
    WF --> SYS[Systems of record]
    A --> T[Telemetry & feedback]
    T --> M[Analytics, alerts, quality and cost review]
    G[Governance control plane] -. environments, DLP, roles, ALM, audit .-> A
    G -. policy .-> K
    G -. policy .-> AC
    O[Human owner / reviewer] --> M
    O --> G
```

See [Reference architecture](docs/reference-architecture.md) for trust boundaries and design decisions.

## Repository contents

```text
.
├── README.md
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── SECURITY.md
├── LICENSE
├── VERSION
├── CITATION.cff
├── docs/
│   ├── quick-start.md
│   ├── governance-framework.md
│   ├── operating-model-and-raci.md
│   ├── reference-architecture.md
│   ├── environment-strategy.md
│   ├── security-and-dlp.md
│   ├── agent-lifecycle-management.md
│   └── monitoring-and-analytics.md
├── templates/
│   ├── agent-intake-checklist.md
│   ├── risk-assessment.md
│   ├── production-readiness-checklist.md
│   ├── governance-review-template.md
│   ├── exception-request.md
│   └── agent-inventory.csv
├── examples/
│   └── sample-agent-governance.md
└── .github/
    ├── ISSUE_TEMPLATE/
    │   ├── bug_report.yml
    │   └── feature_request.yml
    └── pull_request_template.md
```

## How to adopt the kit

- **Small team:** combine operational roles where necessary, while preserving an independent reviewer or risk-acceptance path for moderate- and high-risk cases.
- **Enterprise:** connect the gates to your architecture review, privacy impact assessment, change management, security exception, and service-management processes.
- **Regulated organization:** treat this as a starting point only; map every control to the policies and regulations that apply to you.
- **Existing Power Platform CoE:** add agent-specific fields to your inventory, DLP review, solution pipelines, support model, and compliance reporting.

## Suggested adoption checklist

An organization can treat the baseline as adopted when it has tailored and approved the following practices:

- approved an owner and risk tier for each production agent;
- documented data sources, connectors, actions, channels, and identities;
- separated build/test/production responsibilities as appropriate;
- defined DLP, access, deployment, rollback, monitoring, incident, and retirement controls;
- completed evidence-backed release approval; and
- scheduled recertification based on risk.

## Official Microsoft references

Product behavior changes. Check these sources before implementing controls:

- [Microsoft Copilot Studio security and governance](https://learn.microsoft.com/en-us/microsoft-copilot-studio/security-and-governance)
- [Manage Copilot Studio projects: security and governance guidance](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/sec-gov-intro)
- [Configure data policies for agents](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-data-loss-prevention)
- [Establish an ALM strategy](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/alm)
- [Create and manage solutions in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-solutions-overview)
- [Define your solution architecture](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/architecture-overview)
- [Monitor operations, compliance, and capacity](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/sec-gov-phase5)
- [Monitor agent performance](https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-overview)
- [Measure and improve agent performance with KPIs and analytics](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/analytics)

## Contributing and security

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md). Report vulnerabilities or sensitive findings using [SECURITY.md](SECURITY.md), not a public issue.

## License

Released under the [MIT License](LICENSE). You may use and adapt the materials under that license. Microsoft, Copilot Studio, Power Platform, and related product names are trademarks of their respective owners. This project is independent and community maintained.
