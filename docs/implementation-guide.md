# Implementation Guide — Purchase Requisition Approval

This guide accompanies [`purchase-requisition-approval.bpmn`](../bpmn/purchase-requisition-approval.bpmn).
It's the part a BPMN diagram alone never tells you: who's accountable, how
fast each step should happen, what breaks it, and what to measure.

## Roles (RACI)

| Step | Requester | Manager | Finance | Procurement |
|---|---|---|---|---|
| Complete Requisition Form | **R/A** | C | – | – |
| Manager Approval (≤ $5,000) | I | **R/A** | – | – |
| Manager Approval (> $5,000, first gate) | I | **R/A** | C | – |
| Finance Approval (> $5,000 only) | I | I | **R/A** | – |
| Escalate to Senior Manager | I | **R** | – | – |
| Create Purchase Order | I | I | I | **R/A** |
| Send PO to Vendor | I | – | – | **R/A** |

R = Responsible, A = Accountable, C = Consulted, I = Informed.

## Decision logic

| Gateway | Condition | Routes to |
|---|---|---|
| Amount check | Requisition total ≤ $5,000 | Manager Approval only — single approval gate |
| Amount check | Requisition total > $5,000 | Manager Approval **then** Finance Approval — two approval gates |
| Manager/Finance decision | Rejected | Requisition ends, requester notified with reason (capture rejection reason as a required field — don't let this be a silent dead end) |
| Manager/Finance decision | Approved | Continues to Procurement |

**Why a $5,000 threshold and not something else?** Pick your own number —
this is a placeholder for "your organization's delegation-of-authority
limit." The point of the pattern (skip Finance below a threshold, require
it above) is what's reusable; the exact number never is.

## SLAs and escalation

| Step | Target SLA | Escalation trigger | Escalation action |
|---|---|---|---|
| Manager Approval | 2 business days | No decision after 3 business days | Boundary timer fires → **Escalate to Senior Manager** task → returns to Manager Approval with senior visibility. Non-interrupting: the original approval task stays open in case the manager responds mid-escalation. |
| Finance Approval | 3 business days | Not modeled in this version — see "Extending this template" below | — |
| Create Purchase Order | 1 business day after approval | — | — |

Escalation is only modeled on the Manager Approval step in this version, to
keep the base diagram legible. See "Extending this template" for how to add
the same pattern to Finance Approval.

## Systems and data touchpoints

| Step | Likely system | Data in | Data out |
|---|---|---|---|
| Complete Requisition Form | Procurement/ERP front-end (e.g. SAP Ariba, Coupa, or an internal portal) | Requester, cost center, amount, vendor, justification | Requisition ID |
| Manager / Finance Approval | Same system, or routed via email/Teams/Slack approval bot | Requisition ID, approval decision | Approval timestamp, approver ID |
| Create Purchase Order | ERP (PO module) | Approved requisition data | PO number |
| Send PO to Vendor | ERP or e-procurement platform | PO number | Vendor confirmation (out of scope of this diagram) |

## Metrics worth tracking once this is live

- **Cycle time**: submission → PO sent, broken down by low-value vs. high-value path (the two-gate path should be visibly slower — if it isn't, Finance approval may be a rubber stamp worth reconsidering).
- **Escalation rate**: % of requisitions that hit the 3-day timer. A high rate signals either understaffed approval capacity or a threshold set too low (too many requisitions requiring the same approver).
- **Rejection rate by amount band**: rejections concentrated in one band may indicate the threshold is miscalibrated, or that a specific requester/cost-center needs process coaching.

## Extending this template

- **Add the same escalation pattern to Finance Approval**: copy the boundary
  timer + escalation task pattern used on Manager Approval — attach a
  `boundaryEvent` with a `timerEventDefinition` to `Task_FinanceApproval`,
  route it to a new `Task_EscalateFinance`, and loop back.
- **Add a vendor confirmation step**: extend past "Send PO to Vendor" with a
  receive task or message event if your process needs to wait for
  vendor acknowledgment before considering the requisition fulfilled.
- **Split Manager Approval by delegation limit**: if your organization has
  more than two authority tiers (e.g. Team Lead → Director → VP), replace
  the single Manager Approval task with a sub-process containing a small
  approval chain, keyed off amount bands.
