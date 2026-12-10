# Reference Architecture

This logical architecture identifies trust boundaries and decisions that should appear in an agent design review. It is not a tenant-specific deployment diagram, and not every component or control is available in every agent harness, channel, license, or tenant configuration.

```mermaid
flowchart TB
    subgraph Experience[Experience boundary]
      U[User]
      C[Approved channel]
      U --> C
    end

    subgraph Agent[Copilot Studio environment]
      CS[Agent orchestration]
      TOP[Topics / instructions / generative behavior]
      AUTH[Authentication and user context]
      CS --> TOP
      CS --> AUTH
    end

    subgraph Knowledge[Knowledge boundary]
      KS[Approved knowledge connector]
      SP[SharePoint / Dataverse / approved source]
      KS --> SP
    end

    subgraph Action[Action boundary]
      ACT[Action / flow / connector]
      API[API or system of record]
      ACT --> API
    end

    subgraph Operations[Operations and governance]
      MON[Telemetry, analytics and feedback]
      INV[Inventory, ownership and risk tier]
      DLP[Environment, DLP and access controls]
      CICD[Solution, source control and pipeline]
      IR[Incident and change process]
    end

    C --> CS
    AUTH --> KS
    AUTH --> ACT
    TOP --> KS
    TOP --> ACT
    CS --> MON
    DLP -. constrains .-> CS
    DLP -. constrains .-> KS
    DLP -. constrains .-> ACT
    CICD -. deploys .-> CS
    INV -. governs .-> CS
    MON --> IR
```

## Trust boundaries

### 1. User and channel

Document:

- channel type and owner;
- internal, partner, customer, or anonymous audience;
- authentication method and tenant boundary;
- expected user context and authorization;
- disclosure, consent, acceptable-use, and escalation text;
- rate, abuse, and availability assumptions.

A channel approval does not imply that every agent, data source, or action is allowed in that channel.

### 2. Agent configuration

Document:

- purpose and out-of-scope statements;
- orchestration and instruction design;
- topics, variables, entities, prompts, and fallback behavior;
- model or generative capabilities that can materially affect output;
- ownership and solution/component identifiers;
- prohibited outputs and human escalation.

Treat changes to core instructions, tools/actions, grounding, authentication, or channels as potentially material.

### 3. Identity and authorization

Distinguish:

- maker identity used to configure the agent;
- owner/co-owner roles;
- user identity at runtime;
- connection owner or service identity;
- application identity for custom APIs;
- source-system authorization.

Avoid designs where a broad shared connection causes every user to inherit privileges they do not have in the source system. Where shared identities are required, constrain scope, validate authorization in the action/API, log use, rotate credentials, and obtain explicit approval.

### 4. Knowledge sources

For each source, record:

- owner, classification, system of record, and region;
- connector and authentication mode;
- whether runtime results are permission-trimmed;
- content inclusion/exclusion rules;
- update frequency and freshness SLA;
- unsupported content types or known retrieval gaps;
- retention, deletion, and legal-hold obligations.

Do not treat grounding as a substitute for authorization or content quality.

### 5. Actions and systems of record

For each action, record:

- exact operation and data contract;
- read/write/execute classification;
- identity and permission scope;
- input validation and output filtering;
- idempotency, timeout, retry, and duplicate behavior;
- human confirmation or approval;
- audit event and correlation identifier;
- error handling, compensation, and rollback.

High-impact actions should be decomposed into bounded steps. Prefer a pattern in which the agent proposes, a deterministic service validates, and a human or policy engine authorizes execution.

### 6. Telemetry and feedback

Define:

- what events and content are captured;
- who can access transcripts or diagnostic data;
- retention and redaction rules;
- correlation across agent, flow, API, and source system;
- alert thresholds and incident ownership;
- approved use of data for evaluation and improvement.

Telemetry can contain personal, confidential, or user-provided information. Apply the same classification discipline used for business data.

### 7. Governance and delivery plane

Document:

- environment and security-group model;
- DLP/data policies and connector classifications;
- roles and privileged administration;
- solution, source control, pipeline, and approvals;
- inventory and risk-tier record;
- capacity/licensing ownership;
- incident, change, exception, and retirement processes.

## Architecture decision record checklist

For every production design, answer:

- Why is an agent the right interaction model?
- What is the authoritative source for each class of answer?
- Where is authorization enforced for knowledge and actions?
- Which component can cause the most harm if compromised or wrong?
- What controls reduce the chance that prompt injection can reach data or actions, and how is residual risk detected?
- What must a human approve?
- How are unsupported, uncertain, or harmful requests handled?
- How is every consequential action traced?
- What is the failure-safe state?
- How is the release rolled back or disabled?

## Pattern: read-only knowledge agent

Use when answers come from approved sources and no business action is executed.

Controls:

- verified permission behavior for the selected source and authentication mode;
- source-owner approval and freshness SLA;
- citations or source links where supported;
- explicit uncertainty/fallback behavior;
- no secrets or hidden privileged content;
- quality sampling across user groups and permissions.

## Pattern: transactional agent

Use when the agent initiates or completes a workflow.

Additional controls:

- deterministic server-side validation;
- least-privilege action identity;
- confirmation that shows the final payload;
- authorization independent of natural-language instructions;
- idempotency key and transaction audit;
- bounded retry and failure compensation;
- human approval for consequential actions.

## Pattern: human-reviewed recommendation

Use when the agent assists a consequential decision but should not decide.

Controls:

- separate recommendation from approval;
- show evidence, uncertainty, and limitations;
- prevent protected or irrelevant attributes from influencing the decision;
- require a trained reviewer to document an independent decision;
- monitor override rates and disparate outcomes where applicable;
- retain evidence under the approved records policy.

## Threat scenarios to test

- direct and indirect prompt injection;
- malicious or poisoned knowledge content;
- retrieval of data the test user cannot access;
- action invocation with manipulated parameters;
- instruction conflict and role confusion;
- data exfiltration through an allowed connector or channel;
- secret or personal-data disclosure in errors or telemetry;
- replay, duplicate execution, timeout, and partial failure;
- compromised owner or stale shared connection;
- abusive volume or cost amplification.

Use [Security and DLP](security-and-dlp.md) and the [Risk assessment](../templates/risk-assessment.md) to turn these scenarios into controls and tests.

## Official references

- [Define your solution architecture](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/architecture-overview)
- [Security and governance](https://learn.microsoft.com/en-us/microsoft-copilot-studio/security-and-governance)
- [Configure data policies for agents](https://learn.microsoft.com/en-us/microsoft-copilot-studio/admin-data-loss-prevention)
