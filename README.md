# Database-Driven Workflow Engine

A generic, **configuration-driven** workflow engine built with Java / Spring Boot
and PostgreSQL. Approval flows — the steps, the rules, and who can act — live in the
**database**, so a process can change without touching or redeploying code.

The engine is domain-agnostic. It knows nothing about leave, payroll, or any specific
process; it only understands steps, transitions, actors, and an audit log. That makes
it reusable across any multi-stage approval. This repo demonstrates it running a
**Leave Request approval**.

> **[▶ Live interactive demo](https://ali1067.github.io/workflow-engine-system-design
/)**
> Step through the flow and watch which tables the engine reads and writes on each action.

---

## The Core Idea

> The **engine** drives the *how* — steps, rules, audit.
> The **application layer** decides the *what* — which request, which approver, which action.

Because the flow is data, adding a step or an entire new process is an insert, not a
code change.

---

## Example Flow (Leave Request)

```
Submit
  │
  ▼
Manager Review ──(ask HR)──► Side Consultation ──(respond)──► back to Manager
  │  (approve)
  ▼
Director Review
  │  (approve)
  ▼
HR Office        ◄── shared step: one or many users, any one approves
  │  (approve)
  ▼
Balance Update ──► COMPLETED
```

Each role sends an **action** (SUBMIT, APPROVE, RETURN, CANCEL…). The engine looks up
the rule for that action on the current step and moves the request accordingly.

---

## Data Model

**Business tables (the request):**
- `leave_requests` — the request (employee, dates, `wf_instance_id`)
- `leave_request_details` — leave type, days, attachments

**Engine tables (the workflow):**
| Table | Purpose |
|-------|---------|
| `wf_processes` | the workflow definition |
| `wf_steps` | the steps in a process |
| `wf_step_transitions` | the rulebook: from step + action → next step |
| `wf_instances` | one run per request (current step + status) |
| `wf_step_actors` | who may act on each step, per instance |
| `wf_step_logs` | the audit trail — one row per action |

**The single link between the two worlds:** `leave_requests.wf_instance_id → wf_instances.id`

Config tables are seeded once and only read. Runtime tables are written as the request
moves. Business data is written at submit and never changes after.

---

## What It Demonstrates

- **Config-driven flows** — change the process through data, no redeploy.
- **Reusable engine** — the same code runs any approval process; the demo just runs leave.
- **Clean separation** — business data and workflow state stay independent, joined by one column.
- **Full audit trail** — every action is recorded (who, what, when).
- **Edge cases modelled:**
  - **Return / Recall** — send a request back, or restart it as a new linked run.
  - **Cancel** — close a run cleanly, keeping it visible for record.
  - **Shared step** — several approvers on one step; any one acting advances it.
  - **Acting person on leave** — reassign a step to a stand-in; the log always records who actually acted.
  - **Side consultation** — an approver seeks input from a specialist without moving the request; runs as a separate step, comment not carried forward.

---

## Tech

- **Java / Spring Boot** — engine service + repositories
- **PostgreSQL** — workflow definitions and runtime state
- **JPA / Hibernate** — entity mapping
- Stateless engine methods: `startWorkflow`, `takeAction`, `assignActors`, `getStatus`, `getHistory`

---

## Design Notes

- **Actions are data, not enums** — action codes live in `wf_step_transitions`, so a new
  action is a row, not a code change.
- **Actors are IDs only** — the engine stores actor references; names, roles, and
  availability are resolved by the application layer, keeping the engine domain-free.
- **One instance per run** — a recall closes the old run and opens a new one linked by a
  parent reference, preserving history.

---

## Running the Demo

The interactive walkthrough is a single static `index.html` — open it directly, or view
the hosted version linked above. No build step required.
