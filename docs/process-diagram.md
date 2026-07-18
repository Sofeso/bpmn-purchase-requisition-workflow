# Process Diagram (annotated)

This is a larger, swimlane-annotated version of the process for readers who
don't have a BPMN tool open. The authoritative model — the one to actually
import and adapt — is [`../bpmn/purchase-requisition-approval.bpmn`](../bpmn/purchase-requisition-approval.bpmn).

```mermaid
flowchart TB
    subgraph Requester
        A([Requisition Submitted]) --> B[Complete Requisition Form]
        F([Requisition Rejected])
        K([Requisition Fulfilled])
    end

    subgraph Manager
        C{Amount > $5,000?}
        D[Manager Approval]
        D1[Escalate to Senior Manager]
        E{Approved?}
    end

    subgraph Finance
        G[Finance Approval]
        I{Approved?}
    end

    subgraph Procurement
        H[Create Purchase Order]
        J[Send PO to Vendor]
    end

    B --> C
    C -->|"&le; $5,000"| D
    C -->|"&gt; $5,000"| D
    D -. "boundary timer: 3 business days" .-> D1
    D1 -. "loops back" .-> D
    D --> E
    E -->|No| F
    E -->|"Yes, &le; $5,000"| H
    E -->|"Yes, &gt; $5,000"| G
    G --> I
    I -->|No| F
    I -->|Yes| H
    H --> J
    J --> K
```

## Reading notes

- **Dotted lines** = the boundary timer escalation path (non-interrupting —
  the original Manager Approval task keeps waiting even after escalation
  fires).
- **Two arrows into Manager Approval** from the amount-check gateway
  represent the same task reached via two different conditions — in the
  BPMN file this is one task (`Task_ManagerApproval`) with two incoming
  sequence flows, not two separate approval steps.
- Finance only ever sees requisitions that already passed Manager Approval
  and exceeded the threshold — Finance is a second gate, not a parallel one.
