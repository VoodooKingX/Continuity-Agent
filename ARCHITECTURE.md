# Continuity Agent — Architecture

## 1. Purpose

Continuity Agent is a lightweight agentic system that prevents critical usage-based workflows from failing by monitoring service risk, evaluating policy rules, and autonomously taking one of four actions:

- wait
- buy capacity
- reroute
- stop

The MVP is designed for demo clarity, low technical risk, and strong alignment with Arc/Circle-style nanopayments and usage-based billing.

---

## 2. System goals

### Primary goals
- Detect when a workflow is at risk of interruption.
- Make a bounded economic decision under policy constraints.
- Preserve workflow continuity when justified.
- Explain every decision in a human-readable way.
- Record every intervention in an auditable ledger/timeline.

### Non-goals
- Full production observability stack
- Real enterprise multi-tenancy
- Advanced machine learning predictions
- Complex billing engine
- Many real provider integrations
- Full wallet or settlement infrastructure

---

## 3. MVP scope

The MVP supports:
- 1 workflow type
- 2–3 monitored services
- 3 risk scenarios
- 4 agent actions
- simulated or partially integrated payment authorization flow
- full audit trail for demo reconstruction

Recommended workflow:
- AI inference pipeline with primary provider, backup provider, and emergency provider.

---

## 4. Core domain concepts

### Workflow
A business process that depends on one or more paid services to remain operational.

Suggested fields:
- id
- name
- status (`healthy`, `warning`, `critical`, `stopped`)
- serviceIds[]
- businessPriority
- continuityMode

### Service
A paid dependency used by the workflow.

Suggested fields:
- id
- name
- providerType
- status (`healthy`, `degraded`, `down`)
- creditBalance
- thresholdWarning
- thresholdCritical
- unitCost
- currency
- canTopUp
- canRerouteTo[]
- priority

### Policy
Rules that constrain or authorize agent actions.

Suggested fields:
- id
- dailyBudgetLimit
- perActionSpendLimit
- minBalanceThreshold
- allowedActions[]
- servicePriorityWeights
- reroutePreference
- stopConditions[]
- topUpConditions[]

### Incident
A detected continuity risk event.

Suggested fields:
- id
- workflowId
- serviceId
- incidentType (`low_balance`, `quota_exhausted`, `provider_degraded`)
- severity (`low`, `medium`, `high`, `critical`)
- detectedAt
- summary

### AgentDecision
A decision produced by the decision engine.

Suggested fields:
- id
- incidentId
- chosenAction (`wait`, `buy_capacity`, `reroute`, `stop`)
- rationale
- estimatedCost
- expectedOutcome
- policyChecks[]
- createdAt

### PaymentAuthorization
A simulated or real authorization for a usage-based payment.

Suggested fields:
- id
- decisionId
- targetServiceId
- amount
- currency
- state (`pending`, `authorized`, `settled`, `failed`)
- authorizationType (`simulated`, `nanopayment`)
- createdAt

### AuditEvent
A timeline event used to reconstruct what happened.

Suggested fields:
- id
- type
- entityType
- entityId
- timestamp
- title
- description
- metadata

---

## 5. High-level architecture

### Modules

#### A. Scenario Runner
Responsible for generating demo incidents and changing service state.

Responsibilities:
- trigger predefined scenarios
- mutate balances / health states
- notify domain services

#### B. Service Monitor
Tracks current health and economic state of services.

Responsibilities:
- evaluate service thresholds
- compute service risk level
- expose service and workflow state to UI and decision engine

#### C. Policy Engine
Determines whether an action is allowed.

Responsibilities:
- validate budget constraints
- validate allowed actions
- validate stop/top-up/reroute conditions
- return pass/fail checks for decision engine

#### D. Decision Engine
Core agent logic.

Responsibilities:
- interpret incidents
- compare allowed actions
- select best action
- produce human-readable rationale

Decision priority for MVP:
1. reroute if top-up is disallowed or provider degraded
2. buy capacity if workflow is critical and budget permits
3. wait if risk is not yet critical
4. stop if continuation is not justified

#### E. Payment Layer
Handles simulated or real payment authorization events.

Responsibilities:
- calculate purchase amount
- create authorization records
- update payment state
- write ledger events

#### F. Audit / Ledger Layer
Stores everything the system does.

Responsibilities:
- append immutable timeline events
- support UI reconstruction of the end-to-end flow

#### G. Frontend Dashboard
Displays workflow status, incidents, decisions, budgets, and audit trail.

Responsibilities:
- present current state clearly
- allow scenario triggering
- explain why the agent acted

---

## 6. Data flow

### Main flow
1. Scenario Runner triggers a risk event.
2. Service Monitor updates service/workflow state.
3. Incident is created.
4. Decision Engine requests policy validation from Policy Engine.
5. Policy Engine returns allowed/disallowed actions with reasons.
6. Decision Engine selects one action and writes rationale.
7. If action is `buy_capacity`, Payment Layer creates authorization and ledger records.
8. If action is `reroute`, workflow provider state is updated and logged.
9. UI updates dashboard and audit trail.

---

## 7. State transitions

### Workflow status
- `healthy` → `warning` when service risk rises
- `warning` → `critical` when thresholds or degradation pass critical boundary
- `critical` → `healthy` if intervention succeeds
- `critical` → `stopped` if stop decision is executed

### Payment authorization state
- `pending` → `authorized`
- `authorized` → `settled`
- any state → `failed`

---

## 8. Suggested folder structure

```text
src/
  app/
    dashboard/
    incidents/
    policies/
    ledger/
  components/
    dashboard/
    incidents/
    ledger/
    shared/
  domain/
    workflows/
    services/
    incidents/
    policies/
    decisions/
    payments/
    audit/
  lib/
    utils/
    formatting/
    constants/
  adapters/
    providers/
    payments/
    storage/
  scenarios/
    low-balance.ts
    provider-degraded.ts
    quota-exhausted.ts
  data/
    seed.ts
  docs/
```

Guiding rule:
- UI in `app/` and `components/`
- business logic in `domain/`
- mocks/integrations in `adapters/`
- demo scenarios in `scenarios/`

---

## 9. Architectural rules

- Keep business rules out of UI components.
- Keep provider-specific logic out of the decision engine.
- No direct state mutation from UI into domain logic without an explicit action handler.
- Use descriptive names; avoid generic helpers unless truly reusable.
- Prefer pure functions in the policy and decision layers.
- Every decision that changes state must generate at least one audit event.
- Payment logic must be replaceable: simulated now, real integration later.

---

## 10. Demo scenarios

### Scenario A — Low balance rescue
Primary service balance drops below critical threshold.
Expected action:
- buy capacity or reroute depending on policy

### Scenario B — Provider degradation
Primary provider becomes degraded.
Expected action:
- reroute to backup if allowed

### Scenario C — Budget exhaustion
Service is critical, but budget is exhausted.
Expected action:
- stop or wait, with clear rationale

---

## 11. Acceptance criteria

### Architecture acceptance criteria
- A reader can explain the system in under 2 minutes.
- Each module has one clear responsibility.
- Domain logic is testable without rendering the UI.
- The demo can run with no external provider dependency.
- The payment layer can remain simulated without breaking the core narrative.

---

## 12. Future extensions

Only after MVP:
- more providers
- real payment integration
- richer anomaly scoring
- notifications
- team roles
- historical analytics
- multi-workflow coordination
