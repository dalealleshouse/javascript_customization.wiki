```mermaid
flowchart TB
    subgraph EVENT_LOOP[Event Loop Cycle]
    direction TB
        A[Check Macrotask Queue] --> B{Is queue empty?}
        B -- No --> C[Pop next Macrotask<br/>Run on JS Stack]
        B -- Yes --> D[No Macrotasks -> Idle or End Cycle]
        C --> E[After macrotask,<br/>process Microtask Queue]
        E --> A[Loop back and repeat]
        D --> A
    end
```
