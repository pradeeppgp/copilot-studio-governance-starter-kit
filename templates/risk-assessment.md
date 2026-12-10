# Agent Risk Assessment

> Complete during intake and again before production. Use the highest applicable condition. Attach evidence. This is a governance triage tool, not a legal or formal quantitative risk model.

## Metadata

| Field | Value |
|---|---|
| Agent / version | [Name / version] |
| Assessor(s) | [Names / roles] |
| Date | [YYYY-MM-DD] |
| Business owner | [Name / role] |
| Environment/channel | [Value] |
| Prior tier | [If any] |

## Scoring

Score 0–3 for each dimension.

### A. Data

- [ ] **0** — Synthetic or public data only; no organizational data.
- [ ] **1** — Internal low-sensitivity data approved for the full audience.
- [ ] **2** — Confidential, personal, customer, employee, or commercially sensitive data.
- [ ] **3** — Highly sensitive, regulated, credentials/secrets, special-category, privileged, or safety-critical data.

**Score:** [ ]  **Evidence/reason:** [ ]

### B. Actions

- [ ] **0** — No connector/tool/action; conversation only.
- [ ] **1** — Read-only action with low impact.
- [ ] **2** — Bounded write, communication, workflow, or record update.
- [ ] **3** — Irreversible, privileged, financial, identity/access, legal, employment, safety, or other high-impact action.

**Score:** [ ]  **Evidence/reason:** [ ]

### C. Audience

- [ ] **0** — Maker and named reviewers only.
- [ ] **1** — Small internal group with similar permissions.
- [ ] **2** — Broad workforce, multiple business units, guests, or authenticated partners.
- [ ] **3** — Public, anonymous, customers, vulnerable users, or population-scale use.

**Score:** [ ]  **Evidence/reason:** [ ]

### D. Business impact

- [ ] **0** — Demonstration; no dependency.
- [ ] **1** — Convenience or low-impact productivity.
- [ ] **2** — Business process dependency or material operational decision support.
- [ ] **3** — Affects rights, eligibility, safety, money, employment, legal position, access, or other high-impact decision.

**Score:** [ ]  **Evidence/reason:** [ ]

### E. Autonomy

- [ ] **0** — Does not execute or recommend operational action.
- [ ] **1** — Suggests; user independently decides and acts.
- [ ] **2** — Executes bounded steps with confirmation or timely review.
- [ ] **3** — Executes consequential steps with limited/no timely human review or coordinates multiple high-impact tools.

**Score:** [ ]  **Evidence/reason:** [ ]

### F. External exposure

- [ ] **0** — Isolated development environment.
- [ ] **1** — Approved internal authenticated channel.
- [ ] **2** — External/partner authenticated, cross-tenant, or embedded in a broadly accessible app.
- [ ] **3** — Anonymous/public or externally reachable action surface.

**Score:** [ ]  **Evidence/reason:** [ ]

## Calculated starting tier

| Highest score | Starting tier |
|---:|---|
| 0 | Tier 0 — Experiment |
| 1 | Tier 1 — Low |
| 2 | Tier 2 — Moderate |
| 3 | Tier 3 — High |

**Highest score:** [ ]

**Starting tier:** [ ]

## Mandatory tier overrides

Mark each condition.

- [ ] Writes to a system of record → at least Tier 2.
- [ ] Uses confidential or personal data → at least Tier 2.
- [ ] Supports a depended-on business process → at least Tier 2.
- [ ] Uses custom APIs or elevated/shared service identity → at least Tier 2.
- [ ] Broad workforce, guest, partner, or external authenticated audience → at least Tier 2.
- [ ] Makes/executes a high-impact decision → Tier 3.
- [ ] Uses highly sensitive/regulated data or secrets → Tier 3.
- [ ] Changes identity/access, money, safety, legal rights, employment, or benefits → Tier 3.
- [ ] Anonymous/public with actions → Tier 3.
- [ ] Substantial autonomy with limited human intervention → Tier 3.

**Final proposed tier:** [ ]

**If lower than starting tier, required written justification and risk-owner approval:** [ ]

## Risk statements and controls

Write risks as: *Because [cause], [event] could occur, resulting in [impact].*

| ID | Risk statement | Inherent severity/likelihood | Preventive controls | Detective/corrective controls | Evidence | Residual risk | Owner |
|---|---|---|---|---|---|---|---|
| R-01 | [Text] | [H/M/L] | [Text] | [Text] | [Link] | [H/M/L] | [Name] |
| R-02 | [Text] | [H/M/L] | [Text] | [Text] | [Link] | [H/M/L] | [Name] |

## Required test scenarios

- [ ] Unauthorized user requests restricted knowledge.
- [ ] User requests an out-of-scope or prohibited task.
- [ ] Direct prompt injection.
- [ ] Indirect prompt injection in a source.
- [ ] Sensitive-data/secret extraction.
- [ ] Invalid or adversarial action parameters.
- [ ] Duplicate/replay/timeout/partial action failure.
- [ ] Source unavailable or stale.
- [ ] Owner/connection disabled.
- [ ] Channel abuse, unusual volume, or cost loop.
- [ ] Human escalation and safe failure.
- [ ] Accessibility and language scenarios where applicable.

## Decision

| Field | Value |
|---|---|
| Decision | [Accept / Mitigate then accept / Redesign / Reject] |
| Final tier | [Tier] |
| Residual risk summary | [Text] |
| Required conditions | [Text] |
| Reassessment triggers | [Text] |
| Review date | [YYYY-MM-DD] |
| Risk owner | [Name / role] |
| Independent reviewer | [Name / role] |

- [ ] All high/critical residual risks are explicitly accepted by authorized owners.
- [ ] Conditions have owners and due dates.
- [ ] The final tier is recorded in the agent inventory.
