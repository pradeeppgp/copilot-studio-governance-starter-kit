# Agent Lifecycle Management

Application lifecycle management (ALM) practices can make agent changes more traceable, testable, repeatable, reversible, and supportable. This guide uses Power Platform solutions for transport and dependency management, while recognizing that some settings require separate downstream configuration.

## Lifecycle states

| State | Entry condition | Exit condition |
|---|---|---|
| Proposed | Intake created | Reject, defer, or approve discovery |
| Discovery | Purpose, owner, scope, tier being refined | Design gate decision |
| Development | Approved design and environment | Release candidate created |
| Test/UAT | Candidate deployed to controlled test stage | Evidence complete or candidate rejected |
| Approved | Readiness decision recorded | Scheduled/deployed |
| Production | Validated release serving approved audience | Superseded, suspended, or retired |
| Suspended | Risk, incident, owner, or value concern | Remediated or retired |
| Retired | Service intentionally closed | Evidence retained/disposed per policy |

Keep lifecycle state in the inventory, not only in a project plan.

## Solution strategy

Recommended baseline:

- use a custom solution as the preferred container for governed development and deployment;
- keep source artifacts and documentation in version control;
- use controlled exports/deployments to test and production;
- use managed solutions downstream where appropriate to reduce unmanaged customization; read-only behavior depends on the agent harness, managed-solution settings, and environment controls;
- externalize stage-specific configuration;
- include dependent flows, connection references, environment variables, custom connectors, and required configuration in the release plan;
- record settings and dependencies that do not move with the solution and configure or govern them separately.

Validate the exact solution behavior of each feature in current Microsoft documentation and your tenant.

## Branching and versioning

A simple public/community pattern:

- `main` — releasable, protected;
- short-lived feature/fix branches;
- pull request with peer review and evidence;
- semantic version tags: `MAJOR.MINOR.PATCH`.

Suggested meaning:

- MAJOR — incompatible governance or behavior change;
- MINOR — backward-compatible capability or material content expansion;
- PATCH — correction, small control improvement, or documentation fix.

For agent releases, also maintain a human-readable release name and change summary because solution versions alone may not explain behavior.

## Recommended change record

Every release should identify:

- agent and solution/component identifiers;
- old and new versions;
- business and technical owners;
- change purpose and linked work item;
- changed instructions, topics, knowledge, actions, channels, identities, or dependencies;
- risk-tier impact and whether reassessment is required;
- test evidence;
- deployment window and approvers;
- validation and rollback steps;
- user/support communication.

## Material change triggers

Return to design/risk review when a change adds or alters:

- audience, tenant, channel, or anonymous access;
- sensitive data or a new knowledge source;
- runtime authentication or connection ownership;
- an action, connector, API, tool, or write capability;
- agent autonomy or human-approval behavior;
- a high-impact business process;
- model/orchestration behavior with material effect;
- region, retention, legal, privacy, or compliance scope;
- capacity/cost profile or operational dependency.

Do not hide material changes inside a routine patch label.

## Delivery flow

```mermaid
flowchart LR
    I[Approved intake/design] --> B[Build in development]
    B --> PR[Peer review and source record]
    PR --> P[Package release candidate]
    P --> T[Deploy to test/UAT]
    T --> V[Automated and manual validation]
    V --> G{Readiness gate}
    G -->|Approve| D[Deploy to production]
    G -->|Revise| B
    D --> S[Smoke test and observe]
    S -->|Healthy| O[Operate]
    S -->|Failure| R[Rollback/disable]
```

## Testing layers

### Component tests

- topic/intent routing;
- variable and input validation;
- knowledge retrieval;
- action contracts;
- fallback and escalation;
- localization/accessibility where applicable.

### Integration tests

- identity propagation;
- connector/flow/API behavior;
- source-system authorization;
- timeout, retry, duplicate, and partial failure;
- telemetry correlation;
- DLP and environment-specific configuration.

### Quality and safety evaluation

- representative questions and expected criteria;
- groundedness/source relevance;
- harmful, disallowed, or misleading output;
- prompt injection and data exfiltration attempts;
- unsupported questions and uncertainty;
- action misuse and adversarial parameters;
- user groups with different permissions.

### UAT

Business users validate real tasks, limitations, escalation, support, and measurable value. UAT does not replace technical or security testing.

## Deployment controls

- use a named deployment identity and least privilege;
- separate maker and production-approval roles for Tier 2/3;
- verify target environment, solution version, connections, variables, owners, channels, and DLP;
- deploy in an approved window;
- run deterministic smoke tests;
- observe quality, errors, action outcomes, capacity, and cost;
- record deployment and validation evidence;
- stop or roll back when thresholds are breached.

## Rollback and disablement

Before release, prove that the team can:

- disable the published channel or agent;
- stop or revoke action paths;
- restore a prior solution/configuration where supported;
- recover from partial transactions;
- notify users and support;
- preserve incident evidence;
- reconcile emergency changes into source control.

For irreversible source-system actions, rollback may mean business compensation rather than technical reversal. Document that explicitly.

## Emergency changes

Define:

- what qualifies as emergency;
- who can approve and deploy;
- minimum testing and evidence;
- monitoring window;
- retrospective deadline;
- requirement to merge/rebuild the normal source of truth.

Emergency access must not become the routine path.

## Retirement

1. Confirm business owner and records obligations.
2. Notify users and redirect to an alternative.
3. Disable channels and scheduled/triggered execution.
4. Revoke connections, secrets, service identities, roles, and API access.
5. Remove or archive solution components according to dependency analysis.
6. Handle transcripts, logs, configuration, and evidence under retention policy.
7. Update inventory and cost/capacity allocation.
8. Verify the agent and actions can no longer be invoked.
9. Record retirement date, approver, and residual dependencies.

## Suggested minimum ALM evidence

- [ ] Solution/component inventory
- [ ] Source repository and version/tag
- [ ] Peer review
- [ ] Deployment record
- [ ] Environment configuration mapping
- [ ] Test and UAT evidence
- [ ] Approval record
- [ ] Smoke-test result
- [ ] Rollback/disablement proof
- [ ] Release notes and support communication

## Official references

- [Establish an ALM strategy](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/alm)
- [Create and manage solutions in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/authoring-solutions-overview)
- [Implement ALM for agents with Power Platform](https://learn.microsoft.com/en-us/training/modules/implement-alm-agents-power-platform/)
