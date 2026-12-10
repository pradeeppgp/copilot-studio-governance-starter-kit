# Environment Strategy

An environment strategy can separate experimentation from operational service, constrain who can build and publish, and provide a predictable route to production.

## Objectives

- Reduce the risk of accidental production use from personal or default spaces.
- Isolate data, connectors, capacity, and administrators by purpose and risk.
- Make configuration portable without hard-coded tenant-specific values.
- Provide controlled deployment, validation, rollback, support, and retirement.
- Keep the number of environments understandable and supportable.

## Recommended baseline

| Environment | Purpose | Data | Typical access | Change path |
|---|---|---|---|---|
| Personal/sandbox | Learning and Tier 0 prototypes | Synthetic/public or explicitly approved nonproduction data | Individual makers; expiry enforced | No direct production release; move through the approved solution/source process |
| Team development | Collaborative build and unit/integration test | Nonproduction, masked, or approved test data | Maker team and technical reviewers | Unmanaged/source artifacts; export through pipeline |
| Test/UAT | Release-candidate validation | Representative nonproduction data; tightly controlled production-like integrations | Testers, UAT users, release team | Controlled deployment; no ad hoc edits |
| Production | Approved service only | Production data | Minimum makers/admins; approved users | Managed/controlled deployment and emergency process |

A high-risk program may add integration, performance, preproduction, or regional environments. A small Tier 1 agent may combine test and UAT if evidence and separation remain adequate.

## Environment selection criteria

Decide using:

- risk tier and audience;
- data residency and geography;
- business unit or legal boundary;
- DLP requirements;
- identity and security-group boundary;
- capacity, licensing, and cost ownership;
- release cadence and blast radius;
- support and administration model;
- dependencies on Dataverse, Power Automate, custom connectors, APIs, or other solutions.

Do not create a new environment only to avoid resolving governance or ownership.

## Default environment position

Proposed policy baseline:

- no production agents in the default environment;
- restrict agent creation and connector use as your platform supports and policy permits;
- discover and review existing agents regularly;
- route makers to approved development environments;
- use an exception only when a documented product dependency requires it.

## Access model

For each environment define:

- environment owner and backup;
- administrator group;
- maker group;
- deployment identity;
- support/read-only role;
- user access group or publication policy;
- privileged-access review cadence.

Use groups rather than direct assignments when practical. Remove access when employment, role, project, or ownership changes. Avoid standing privileges for emergency administration when just-in-time processes are available.

## Managed controls

Where licensed and appropriate, evaluate Power Platform managed-environment capabilities and your tenant's current feature set. Treat management features as enforcement aids, not a complete governance program.

Potential control areas include:

- maker onboarding and visibility;
- environment routing;
- sharing limits;
- data policies;
- usage insights;
- solution pipelines;
- compliance and administrative reporting.

Confirm availability and behavior in current Microsoft documentation and in a nonproduction tenant/environment before standardizing.

## DLP alignment

In this starter-kit model, every governed environment maps to a named data-policy baseline:

| Baseline | Intended use | Connector posture |
|---|---|---|
| Experiment | Tier 0 learning | Minimal approved set; no production systems or sensitive data |
| Standard internal | Tier 1 internal agents | Approved business connectors; unnecessary connectors blocked |
| Controlled business | Tier 2 workflows/data | Explicit connector allowlist and action review |
| Restricted/high impact | Tier 3 | Dedicated environment, narrow allowlist, enhanced monitoring and approvals |

These baseline names and tier mappings are governance examples, not Microsoft policy names or mandatory product configurations.

Document which policy wins if several policies apply. Test changes before production because policy changes can disrupt existing agents and flows.

## Configuration portability

Keep environment-specific values out of agent logic where supported:

- URLs and endpoint names → environment variables or approved configuration;
- connections → connection references or stage-specific bindings;
- secrets → approved secret store or secure connection mechanism;
- recipients and queues → configuration data;
- feature flags → governed configuration;
- IDs tied to one environment → documented mapping.

Do not place secrets in prompts, topics, ordinary variables, README files, or source control. Use supported secret and connection mechanisms that meet organizational policy.

## Production rules

A production environment should have:

- approved business and technical owners;
- security-group or equivalent access boundary;
- constrained maker/admin membership;
- named DLP baseline;
- deployment through an approved solution/pipeline process;
- backup, export, or recovery approach appropriate to dependencies;
- capacity and licensing owner;
- monitoring and incident integration;
- inventory and recertification record;
- tested disablement and rollback procedure.

Direct production editing should normally be prohibited or limited to documented emergencies. Reconcile any emergency change back into the source and normal delivery path.

## Naming and metadata convention

Example environment name:

`<Region>-<BusinessUnit>-<Purpose>-<Stage>`

Example agent display name:

`<Business capability> — <Audience> — <Stage>`

Suggested minimum metadata:

- business owner;
- technical owner;
- cost center;
- risk tier;
- lifecycle state;
- data classification;
- review date;
- repository/solution link;
- support contact.

## Capacity and cost

Before release:

- identify the license/capacity model that applies;
- estimate volume, peak use, action calls, and growth;
- name the budget/capacity owner;
- define warning and escalation thresholds;
- test costly failure loops and abusive volume;
- include cost in monthly operations review.

Do not hard-code price assumptions in policy; commercial terms and metering can change.

## Environment lifecycle

1. Request and approve purpose, owner, region, tier, and policy baseline.
2. Create through the approved admin process.
3. Apply groups, DLP, monitoring, naming, and ownership.
4. Validate with a control checklist.
5. Recertify ownership, access, use, and cost.
6. Quarantine unused/orphaned assets.
7. Export or retain required evidence.
8. Remove connections, identities, data, and environment when retirement is approved.

## Evidence checklist

- [ ] Environment diagram and purpose are documented.
- [ ] Security groups/roles and owners are recorded.
- [ ] DLP baseline is named and tested.
- [ ] Region, residency, and capacity decisions are recorded.
- [ ] Development-to-production route is documented.
- [ ] Environment-specific configuration is externalized.
- [ ] Direct production changes are controlled.
- [ ] Backup/recovery and disablement are tested.
- [ ] Recertification and retirement process is scheduled.

## Official references

- [Environments overview](https://learn.microsoft.com/en-us/power-platform/admin/environments-overview)
- [Managed Environments overview](https://learn.microsoft.com/en-us/power-platform/admin/managed-environment-overview)
- [Configure data policies for agents](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-data-loss-prevention)
- [Overview of pipelines in Power Platform](https://learn.microsoft.com/en-us/power-platform/alm/pipelines)
