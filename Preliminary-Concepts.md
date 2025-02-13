# Preliminary Concepts

Concept requite for understanding the rest of this presentation:

## OS Concepts

- **Process** - An instance of a running program, isolated memory space.
- **Thread** - Lightweight concurrency within a process, share memory, can run
  truly parallel.
- **I/O Request** - A call for data from an external resource (disk, network,
  etc.).

```mermaid
---
title: Simplified I/O Request
---
flowchart LR

    subgraph US[User Space]
        A[App make request]
        S((Thread sleeps<br>waiting...))
        R[App consumes data]
    end

    subgraph KS[Kernel Space]
        B[Kernel receives I/O request]
        D[Data arrives]
        W[Kernel wakes thread]
    end

    A --> B
    B --> S
    S --> D
    D --> W
    W --> R
    R --> A
```

## Performance Concepts

- **Latency** - The time (delay) it takes for a single operation or request to
  complete.
- **Throughput** - The volume of work a system can handle over a given time
  (e.g., requests per second, tasks completed per minute).
