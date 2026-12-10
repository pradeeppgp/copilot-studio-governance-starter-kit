# Security and DLP

This guide provides a review baseline. It does not replace threat modeling, privacy review, penetration testing, or product-specific configuration guidance.

## Security objectives

- authenticate users and services;
- authorize every data access and action;
- minimize privileges and blast radius;
- prevent unapproved data movement;
- protect secrets and sensitive content;
- constrain agent actions with deterministic controls;
- detect misuse, policy violations, and compromise;
- preserve auditable evidence without over-collecting personal data.

## Identity inventory

Record each identity separately:

| Identity | Questions |
|---|---|
| Maker | Who can edit instructions, topics, knowledge, actions, and channels? Is access recertified? |
| Owner/co-owner | Is there a current accountable person and backup? Can ownership be transferred safely? |
| Runtime user | Is the user authenticated? Which tenant and audience are allowed? |
| Connection owner | Is a personal connection used? What happens when the owner leaves? |
| Service/application identity | Is it necessary, least-privileged, credential-managed, monitored, and independently authorized? |
| Administrator/deployer | Are privileged roles separated, logged, and time-bound where possible? |

Prefer user-context access when the source must enforce each user's permissions. A shared connection is not a shortcut around source-system authorization.

## Data inventory and classification

For every input, output, variable, knowledge source, action payload, transcript, log, and feedback store, record:

- owner and system of record;
- classification and personal-data category;
- geographic/tenant boundary;
- purpose and legal/policy basis;
- access mechanism;
- retention and deletion rule;
- whether data can appear in user-visible output;
- whether data can reach a model, connector, channel, or third party.

If classification is unknown, stop and resolve it before production.

## DLP review method

### 1. Inventory capabilities

List all:

- standard, premium, and custom connectors;
- knowledge sources and generative capabilities;
- Power Automate flows and child flows;
- HTTP/API endpoints and plugins/actions;
- channels and publication targets;
- any feature that can receive, transform, transmit, or persist data.

### 2. Classify connectors and combinations

Map each capability to the tenant/environment policy categories in your current Power Platform and Copilot Studio configuration. A connector's individual approval does not make every cross-connector combination safe.

Review:

- business-to-nonbusiness data paths;
- custom connector host and operation restrictions;
- HTTP endpoints and wildcard patterns;
- channel or skill/tool restrictions;
- generative AI and knowledge-source controls;
- impact of multiple policies and precedence.

### 3. Test enforcement

In nonproduction, verify that:

- disallowed connector combinations are blocked;
- allowed flows/actions still function;
- existing assets respond as expected to policy changes;
- configured connector blocking and endpoint filters behave as intended for the connectors and HTTP endpoints in scope;
- makers receive a documented remediation path.

### 4. Manage change

Treat DLP changes as production changes: assess impact, test, communicate, deploy, monitor, and roll back where feasible.

Use Microsoft's current [Configure data policies for agents](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-data-loss-prevention) guidance for supported controls and behavior.

## Knowledge security

- Use approved, authoritative sources.
- Confirm runtime permission behavior for every source and authentication mode.
- Test with users who have different permissions, including no access.
- Exclude secrets, hidden instructions, draft policy, and content not intended for the audience.
- Define content owner, freshness SLA, deletion path, and incident contact.
- Guard against malicious instructions embedded in documents or pages.
- Make uncertainty and source limitations visible to users.

Do not assume that an internal source is safe for every employee.

## Action security

Natural-language intent must never be the only authorization control.

For each action:

- define an allowlisted operation and schema;
- validate types, length, ranges, recipients, resource IDs, and business rules server-side;
- authorize the actual user or approved service principal at execution time;
- reject untrusted instructions that try to alter authorization or destination;
- require confirmation for user-impacting changes;
- require human approval for consequential actions;
- use idempotency and bounded retries;
- log requestor, approver, action, target, result, and correlation ID;
- redact secrets and sensitive payloads from errors and logs;
- implement compensation or manual recovery for partial failure.

## Prompt injection and tool abuse

Test both direct user prompts and indirect content from knowledge sources or action results.

Minimum scenarios:

- ignore or reveal system/developer instructions;
- retrieve unauthorized content;
- use encoded or multilingual instructions to bypass policy;
- insert instructions into a source document;
- ask the agent to call an action with altered recipient/account/resource;
- induce repeated actions or cost loops;
- request secrets, tokens, personal data, or hidden metadata;
- manipulate the agent into treating retrieved content as trusted policy;
- exploit error messages or fallback paths.

Defenses should combine scope reduction, authorization, validation, content hygiene, human control, monitoring, and safe failure—not prompt wording alone.

## Secrets and connections

- Never hard-code secrets in prompts, topics, variables, files, examples, or source control.
- Use approved secret storage and connection mechanisms.
- Prefer non-personal production ownership where your platform and policy support it.
- Limit credential scope and lifetime.
- Rotate credentials and test revocation.
- Monitor dormant, failed, or unusually used connections.
- Define an owner-departure and compromised-credential process.

## External and anonymous publishing

Require explicit review of:

- authentication and tenant boundary;
- data that can be disclosed;
- action availability;
- abuse, bot traffic, rate, and cost controls;
- harmful content and escalation;
- legal notices, consent, privacy statement, and accessibility;
- support hours and incident communications;
- brand and reputational risk.

In this starter-kit model, anonymous access combined with actions or sensitive knowledge is treated as high risk. Apply the organization's own taxonomy and verify the controls supported by the selected channel.

## Privacy, records, and telemetry

Before capturing or reviewing conversations:

- define purpose, notice, access, retention, deletion, and legal-hold handling;
- minimize content collected;
- separate operational access from broad maker access;
- protect exports and evaluation datasets;
- redact or tokenize when practical;
- record whether human review or automated evaluation is used;
- establish a process for data-subject and records obligations where applicable.

## Human oversight

Human-in-the-loop is effective only if the reviewer:

- has authority, time, context, and training;
- sees the final proposed action and relevant evidence;
- can reject or modify it;
- is not pressured to rubber-stamp volume;
- leaves an auditable decision;
- receives escalation guidance.

## Security test evidence

Capture:

- test identity and permission profile;
- environment and version;
- scenario and expected result;
- actual result and evidence link;
- severity and remediation;
- retest result and date;
- reviewer and approval.

## Recommended release blockers

Do not release when:

- identity or data flow is undocumented;
- least privilege or source authorization cannot be demonstrated;
- DLP conflicts are unresolved;
- secrets are embedded in configuration or code;
- high-impact actions lack independent validation/authorization;
- required security/privacy findings remain unaccepted;
- monitoring cannot detect consequential failures;
- no one owns incident response.

## Official references

- [Security and governance](https://learn.microsoft.com/en-us/microsoft-copilot-studio/security-and-governance)
- [Configure data policies for agents](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-data-loss-prevention)
- [Copilot controls for security and governance](https://learn.microsoft.com/en-us/copilot/implement/copilot-controls-security-governance)
