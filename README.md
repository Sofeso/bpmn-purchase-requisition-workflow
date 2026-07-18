# Purchase Requisition Approval — BPMN Process Template

A reusable, ready-to-import BPMN 2.0 process model for purchase requisition
approval, plus the implementation guide a team actually needs to run it:
roles (RACI), SLAs, escalation rules, and the data/systems each step touches.

Built as a workflow-automation starting point for tools that consume BPMN
2.0 directly (Camunda, jBPM/Flowable, bpmn.io, SAP Signavio, most modern
BPM/RPA platforms), not a vendor-specific export.

## Why this process

Purchase requisition approval is one of the most commonly automated business
processes — it has everything a workflow template needs to demonstrate:
value-based routing (a gateway, not just a straight line), multiple
approving roles, a rejection path, and a realistic exception (an approver
who doesn't respond in time). That combination is what makes it a genuinely
reusable reference rather than a "happy path only" toy diagram.

## What's in this repo

```
bpmn/
  purchase-requisition-approval.bpmn   # BPMN 2.0 XML — import into Camunda Modeler, bpmn.io, etc.
docs/
  implementation-guide.md              # roles, SLAs, escalation, systems, metrics
  process-diagram.md                   # Mermaid rendering (renders natively on GitHub)
```

## Process overview

```mermaid
flowchart LR
    A([Requisition Submitted]) --> B[Complete Requisition Form]
    B --> C{Amount > $5,000?}
    C -->|"&le; $5,000"| D[Manager Approval]
    C -->|"&gt; $5,000"| D
    D -. "3 business days elapse" .-> D1[Escalate to Senior Manager]
    D1 --> D
    D --> E{Approved?}
    E -->|No| F([Requisition Rejected])
    E -->|"Yes, &le; $5,000"| H[Create Purchase Order]
    E -->|"Yes, &gt; $5,000"| G[Finance Approval]
    G --> I{Approved?}
    I -->|No| F
    I -->|Yes| H
    H --> J[Send PO to Vendor]
    J --> K([Requisition Fulfilled])
```

See [docs/implementation-guide.md](docs/implementation-guide.md) for the
full RACI, SLA table, and integration notes, and
[docs/process-diagram.md](docs/process-diagram.md) for a larger annotated
version of the diagram above.

## Using the BPMN file

1. Open [bpmn/purchase-requisition-approval.bpmn](bpmn/purchase-requisition-approval.bpmn)
   in [bpmn.io](https://demo.bpmn.io/), [Camunda Modeler](https://camunda.com/download/modeler/),
   or any BPMN 2.0-compliant tool.
2. It's organized into four lanes — Requester, Manager, Finance, Procurement
   — matching the roles in the implementation guide.
3. Adjust the `$5,000` threshold, the `P3D` (3-day) escalation timer, and the
   task/lane names to match your organization, then wire the tasks to your
   own forms/services if you're deploying it on an execution engine
   (Camunda, Flowable) rather than using it as a reference diagram.

## License

Content in this repo is licensed under [CC BY 4.0](LICENSE) — reuse, adapt,
and redistribute it, including commercially, with attribution.

## Disclosure

Drafted with AI assistance (Claude) and reviewed by a human before
publishing. The BPMN XML was validated for well-formedness and internal
consistency (no dangling references, every node has a diagram shape) with a
script before publishing, but wasn't opened in Camunda Modeler/bpmn.io by a
person — if you spot a layout glitch when you import it, please open an
issue.
