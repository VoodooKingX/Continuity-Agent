# Continuity Agent — Build Tasks

## Working principles

- Build the smallest coherent version first.
- One task at a time.
- No hidden refactors.
- No new dependency without explicit approval.
- Every completed task must leave the app in a runnable state.
- Every domain-changing task must include acceptance criteria.

---

## Phase 0 — Project setup

### Task 0.1 — Confirm implementation plan
Deliverable:
- short plan in bullets
Acceptance criteria:
- scope matches PRD
- architecture modules are respected

### Task 0.2 — Initialize project
Deliverable:
- base app scaffold
Acceptance criteria:
- app runs locally
- lint/typecheck scripts available
- basic folder structure created

### Task 0.3 — Create project docs
Deliverable:
- README.md
- PRD.md
- ARCHITECTURE.md
- TASKS.md
Acceptance criteria:
- docs are readable and aligned

---

## Phase 1 — Domain foundation

### Task 1.1 — Define core types and models
Deliverable:
- Workflow
- Service
- Policy
- Incident
- AgentDecision
- PaymentAuthorization
- AuditEvent
Acceptance criteria:
- types compile
- fields match architecture doc

### Task 1.2 — Seed demo data
Deliverable:
- 1 workflow
- 3 services
- 1 default policy
Acceptance criteria:
- app can render using seeded data only

### Task 1.3 — Create state management approach
Deliverable:
- simple in-memory store or equivalent
Acceptance criteria:
- state can update predictably
- no unnecessary complexity

---

## Phase 2 — Read-only dashboard

### Task 2.1 — Build dashboard layout
Deliverable:
- main dashboard shell
Acceptance criteria:
- sections for workflow, services, incidents, budget, audit

### Task 2.2 — Build service status cards
Deliverable:
- cards showing balance, health, unit cost, thresholds
Acceptance criteria:
- healthy/warning/critical states visually distinct

### Task 2.3 — Build policy summary panel
Deliverable:
- policy box with budget and allowed actions
Acceptance criteria:
- current rules visible without reading code

### Task 2.4 — Build audit timeline UI
Deliverable:
- timeline component
Acceptance criteria:
- seed events render in order
- event copy is readable

---

## Phase 3 — Scenario runner

### Task 3.1 — Implement low balance scenario
Deliverable:
- trigger button
Acceptance criteria:
- service balance falls below critical threshold
- incident is created

### Task 3.2 — Implement provider degraded scenario
Deliverable:
- trigger button
Acceptance criteria:
- provider status changes
- workflow risk updates

### Task 3.3 — Implement budget exhausted scenario
Deliverable:
- trigger button
Acceptance criteria:
- decision engine later can test “do not spend” path

---

## Phase 4 — Agent logic

### Task 4.1 — Implement risk evaluation helpers
Deliverable:
- functions to derive service/workflow risk
Acceptance criteria:
- deterministic outputs from seeded scenarios

### Task 4.2 — Implement policy engine
Deliverable:
- policy validation functions
Acceptance criteria:
- returns pass/fail per candidate action
- includes reasons

### Task 4.3 — Implement decision engine
Deliverable:
- chooseAction() logic
Acceptance criteria:
- supports wait / buy_capacity / reroute / stop
- returns concise rationale
- works for all three demo scenarios

### Task 4.4 — Connect agent decisions to UI
Deliverable:
- decision card/panel
Acceptance criteria:
- latest decision is visible after each scenario

---

## Phase 5 — Payment and ledger

### Task 5.1 — Implement payment authorization model
Deliverable:
- simulated authorization records
Acceptance criteria:
- payment event created on buy_capacity

### Task 5.2 — Implement ledger updates
Deliverable:
- ledger entries tied to decision/payment flow
Acceptance criteria:
- full decision → payment → outcome chain is visible

### Task 5.3 — Reflect service continuity outcome
Deliverable:
- service/workflow state updates after action
Acceptance criteria:
- successful buy/reroute restores continuity in demo

---

## Phase 6 — Polish

### Task 6.1 — Improve copy and explanation
Deliverable:
- human-readable labels and rationales
Acceptance criteria:
- non-technical viewer understands the flow

### Task 6.2 — Add empty/error/loading states
Deliverable:
- robust UI states
Acceptance criteria:
- app does not look broken during edge cases

### Task 6.3 — Add demo mode reset
Deliverable:
- reset button
Acceptance criteria:
- app returns to initial seed state reliably

### Task 6.4 — Final QA
Deliverable:
- verified demo path
Acceptance criteria:
- no console errors
- no dead buttons
- one full demo under 90 seconds

---

## Stretch tasks

Only if core is finished:
- charts/history
- real provider adapter
- real payment integration
- notification hooks
- multiple workflows

---

## Definition of done

A task is done only if:
- code is understandable
- acceptance criteria pass
- no unrelated files were changed
- the app still runs
- the change is documented if needed
