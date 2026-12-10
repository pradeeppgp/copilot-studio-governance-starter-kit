# Monitoring and Analytics

Monitoring should answer six questions:

1. Is the agent delivering the intended business value?
2. Are answers and actions sufficiently accurate, grounded, and useful?
3. Is the service reliable and supportable?
4. Is it operating safely and within policy?
5. Are users adopting it appropriately?
6. Is cost/capacity proportional to value?

## Measurement plan

Define each KPI before release:

Copilot Studio's built-in Monitor experience and available metrics vary by agent harness and session type. Use current product documentation to determine what is available, then add platform, flow, API, or business-system telemetry where the built-in view does not cover the required control.

| Field | Description |
|---|---|
| KPI | Plain-language measure |
| Purpose | Decision the metric supports |
| Formula | Numerator, denominator, exclusions |
| Source | System/report and owner |
| Segment | Channel, locale, user group, scenario, version |
| Baseline/target | Current value and desired range |
| Warning/critical threshold | Trigger and severity |
| Cadence | Real-time, daily, weekly, monthly |
| Owner | Person responsible for response |
| Retention/classification | How evidence is protected |

Avoid a dashboard with metrics that have no owner or decision.

## KPI categories

### Business value

- completed user outcome;
- containment/self-service rate where appropriate;
- time saved or cycle-time reduction;
- reduction in transfers or manual handling;
- user satisfaction and task success;
- value per unit of capacity/cost.

### Quality

- answer acceptance or helpfulness;
- groundedness and source relevance;
- unsupported/unknown handling;
- escalation appropriateness;
- action success and correctness;
- evaluator disagreement and human override.

Do not use one aggregate quality score without scenario-level analysis.

### Reliability

- availability and publish/channel health;
- failed sessions or action errors;
- latency by component;
- timeout, retry, and duplicate rate;
- dependency/connection failures;
- incident count and recovery time.

### Safety and compliance

- unauthorized access attempts and denied actions;
- DLP or policy violations;
- sensitive-data or secret exposure findings;
- prompt-injection test failures;
- harmful or prohibited content events;
- exception count/age;
- overdue access, owner, or content recertification.

### Adoption and experience

- active users and sessions;
- repeat use;
- drop-off/abandonment;
- fallback and escalation rate;
- top intents and unmet needs;
- accessibility or channel-specific issues.

### Capacity and cost

- usage against entitlement/budget;
- cost trend by agent, channel, scenario, or business unit where measurable;
- spikes and abusive loops;
- unused capacity or idle agents;
- forecast versus actual.

Validate current licensing and metering rather than embedding static price assumptions.

## Baseline operational dashboard

| Signal | Suggested owner | Review cadence | Example response |
|---|---|---|---|
| Critical action failures | Operations | Near-real-time/daily | Disable action, open incident, use fallback |
| Authentication/connection failures | Technical owner | Daily | Repair/rebind connection; verify expiry/ownership |
| Quality sample below threshold | Product owner | Weekly | Analyze scenario/source/version; revise and retest |
| Sensitive-data event | Security/privacy | Immediate | Contain, preserve evidence, follow incident process |
| Usage/cost anomaly | Platform/cost owner | Daily/weekly | Rate/control review; detect loops or abuse |
| Stale source/content | Data owner | Weekly/monthly | Refresh, remove, or display limitation |
| Owner/review expiry | Governance owner | Monthly | Recertify, restrict, suspend, or retire |

## Conversation and quality review

Conversation data may be sensitive. Define:

- who can review it and for what purpose;
- sampling method and reviewer training;
- redaction/minimization;
- retention and secure export controls;
- evaluator rubric and calibration;
- escalation for security/privacy findings;
- prohibition on unrelated employee monitoring.

For quality sampling, stratify by:

- top and high-risk scenarios;
- successful and failed outcomes;
- audience/permission groups;
- language/channel;
- new version or changed source;
- low-confidence/fallback cases;
- action versus knowledge-only sessions.

## Evaluation set

Maintain a versioned set containing:

- scenario and user intent;
- test identity/permission profile;
- expected source or allowed action;
- unacceptable outcomes;
- scoring rubric;
- risk weight;
- last reviewed date and owner.

Include ordinary, edge, adversarial, unauthorized, ambiguous, and out-of-scope inputs. Do not copy production personal data into the set unless approved and protected.

## Alert design

Each alert should define:

- signal and threshold;
- severity;
- deduplication/suppression rule;
- on-call or owner;
- diagnostic steps;
- containment action;
- communication path;
- closure evidence.

Examples of critical alerts:

- unauthorized or consequential action succeeded;
- sensitive data was disclosed to an unauthorized user/channel;
- repeated transaction or cost loop;
- compromised owner/service connection;
- material agent behavior changed without approved release.

## Incident severity example

| Severity | Example | Target response posture |
|---|---|---|
| Sev 1 | Active sensitive-data exposure, unauthorized high-impact action, broad compromise | Immediate containment, incident command, executive/security/privacy notification per policy |
| Sev 2 | Major outage, repeated wrong business action, widespread harmful output | Urgent disable/restrict, investigation, stakeholder communication |
| Sev 3 | Limited quality/reliability issue with workaround | Prioritized remediation and trend monitoring |
| Sev 4 | Minor defect or improvement | Backlog and planned release |

Use your organization's existing incident severity and notification rules if they differ.

## Review cadence by tier

| Activity | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| Operations/error review | Weekly | Daily/weekly | Continuous/daily |
| Quality sample | Monthly | Weekly/monthly | Weekly or risk-defined |
| Cost/capacity | Monthly | Monthly | Weekly/monthly |
| Owner/access recertification | Annual | Semiannual | Quarterly |
| Full governance review | Annual | Semiannual | Quarterly or after material events |
| Adversarial/security retest | At material change | Semiannual/material change | Quarterly/material change |

These are starting points, not universal service levels.

## Improvement loop

1. Detect trend, incident, feedback, or unmet need.
2. Classify severity and risk.
3. Contain if necessary.
4. Identify whether cause is source content, instruction, routing, action, identity, dependency, user experience, or policy.
5. Create a controlled change and regression tests.
6. Deploy through ALM.
7. Verify the metric and unintended effects.
8. Update patterns, training, and governance controls.

## Retirement signals

Consider restriction or retirement when:

- no accountable owner exists;
- intended business value is not demonstrated;
- use is persistently negligible;
- content cannot be kept current;
- cost is disproportionate;
- safer or simpler capability replaces it;
- repeated incidents remain unresolved;
- policy or legal basis changes.

## Official references

- [Monitor agent performance](https://learn.microsoft.com/en-us/microsoft-copilot-studio/analytics-overview)
- [Measure and improve agent performance](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/analytics)
- [Monitor operations, compliance, and capacity](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/sec-gov-phase5)
