# Preliminary Concepts

Concepts requite for understanding the rest of this presentation:

## Performance Concepts

- **Latency** - The time (delay) it takes for a single operation or request to
  complete.
- **Throughput** - The volume of work a system can handle over a given time
  (e.g., requests per second, tasks completed per minute).

## OS Concepts

- **Process** - An instance of a running program, isolated virtual memory space.
- **Thread** - Lightweight concurrency within a process, share memory, can run
  truly parallel.
- **I/O Request** - A call for data from an external resource (disk, network,
  etc.).

```mermaid
---
title: Simplified Blocking I/O Request
---
flowchart TD
    subgraph KS[Kernel Space]
        B[Kernel receives I/O request]
        D[Data arrives]
        W[Kernel wakes thread]
    end

    subgraph US[User Space]
        A[App make request]
        S((Thread sleeps<br>waiting...))
        R[App consumes data]
    end



    A --> B
    B --> S
    S --> D
    D --> W
    W --> R
```

## Performance Concepts

- **Latency** - The time (delay) it takes for a single operation or request to
  complete.
- **Throughput** - The volume of work a system can handle over a given time
  (e.g., requests per second, tasks completed per minute).
- **CPU-Bound** - A workload primarily limited by processor speed. Tasks spend
  most of their time performing computations.
- **I/O-Bound** - A workload primarily limited by waiting on IO Requests. The
  bulk of the time the thread remains idle waiting on data from the OS.

---

[<-Back](Part-2-Home) [Next->](Concurrency)
