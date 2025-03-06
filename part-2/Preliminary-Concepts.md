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

## Workload Concepts

- **CPU-Bound** - A workload primarily limited by processor speed. Tasks spend
  most of their time performing computations.
  > **PRO TIP**:  
  > Never run CPU-Bound loads on a web server. Shuffle those off to dedicated
  > servers using a queue.
- **I/O-Bound** - A workload primarily limited by waiting on IO Requests. The
  bulk of the time the thread remains idle waiting on data from the OS.

## Pop Quiz

1. A single HTTP GET request takes 250 milliseconds from start to finish. Is
   this the request's Latency or Throughput?

    <details>
      <summary>Show Answer</summary>
      Latency
    </details>

1. A web server is capable of processing 1,200 requests per minute. Is this the
   server's Latency or Throughput?

    <details>
      <summary>Show Answer</summary>
      Throughput  
    </details>

1. An application calls `read()` to fetch data from disk, and the thread is
   paused until the data is available. What type of request is this?

    <details>
      <summary>Show Answer</summary>
      I/O request in blocking mode
    </details>

1. A server spends most of its time waiting for responses from a remote
   database. The load is...?

    <details>
      <summary>Show Answer</summary>
      I/O-bound
    </details>

1. A function performs intensive mathematical calculations (e.g., recursive
   Fibonacci) with no waiting on external data. The load is...?

    <details>
      <summary>Show Answer</summary>
      CPU-bound
    </details>

## Bonus Content

- [IO Request Deep Dive](part-2/IO-Request)

---

[<-Back](part-2/Part-2-Home) [Next->](part-2/Concurrency)
