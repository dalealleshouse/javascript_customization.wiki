# JavaScript Event Loop

```mermaid
flowchart TD
    %% Host Environment
    subgraph Host_Env[Host Environment]
      AP[External APIs]
      MT[Macrotask Queue]
      EL[Event Loop]
    end

    %% JavaScript Engine
    subgraph JS_Engine[JavaScript Engine]
      CS[Call Stack]
      µT[Microtask Queue]
    end

    %% Flow between components
    AP -->|Async operation completes| MT
    EL -->|Push macrotask until empty| CS
    EL -->|Push microtask until empty| CS
    MT --> EL
    CS -->|Task executes - may schedule micro| µT

```

```mermaid
flowchart TD
    %% Host Environment
    subgraph Host_Env[Host Environment]
      AP[External APIs]
      MT[Macrotask Queue]
      EL[Event Loop]
    end

    %% JavaScript Engine
    subgraph JS_Engine[JavaScript Engine]
      CS[Call Stack]
      µT[Microtask Queue]
    end

    %% Flow between components
    AP -->|Async operation completes| MT
    EL -->|Selects next macro task| MT
    MT -->|Pushes task into| CS
    CS -->|Task executes - may schedule microtasks| µT
    µT -->|All microtasks processed| EL
```

```mermaid
flowchart TD
    subgraph "Host Environment"
      A[Event Loop]
      B[Macrotask Queue]
      C[External APIs]
    end

    subgraph "JavaScript Engine"
      D[Call Stack]
      E[Microtask Queue]
    end

    C -->|Async ops complete| B
    A -->|Selects next task| B
    A -->|Pushes task onto| D
    D -->|Task completes| E
    E -->|All microtasks processed| A

```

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

```mermaid
sequenceDiagram
    participant Browser
    participant CallStack
    participant WebAPIs
    participant TaskQueue
    participant MicrotaskQueue

    loop Event Loop
        Browser->>CallStack: Check Call Stack
        alt Call Stack is empty
            Browser->>TaskQueue: Check Task Queue
            alt Task Queue is not empty
                TaskQueue->>CallStack: Move oldest task to Call Stack
                activate CallStack
                CallStack->>WebAPIs: Execute task (e.g., setTimeout, fetch)
                WebAPIs-->>CallStack: Callback/Promise resolution
                deactivate CallStack
                CallStack->>MicrotaskQueue: Add microtask (e.g., Promise then/catch)
            end
            Browser->>MicrotaskQueue: Check Microtask Queue
            alt Microtask Queue is not empty
                MicrotaskQueue->>CallStack: Move all microtasks to Call Stack
                activate CallStack
                CallStack-->>MicrotaskQueue: Execute microtasks
                deactivate CallStack
            end
        end
    end
```

---

[<-Back](JavaScript-Concurrency) [Next->]()
