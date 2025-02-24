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
- **I/O-Bound** - A workload primarily limited by waiting on IO Requests. The
  bulk of the time the thread remains idle waiting on data from the OS.

## Pop Quiz

### Question 1: Latency vs. Throughput

**Scenario:**  
A single HTTP GET request takes 250 milliseconds from start to finish. Is this
the request's Latency or Throughput?

<details>
  <summary>Show Answer</summary>
  **Answer:** Latency.  
  *Explanation:* Latency measures the delay for a single operation or request to
  complete.
</details>

---

### Question 2: Latency vs. Throughput

**Scenario:**  
A web server is capable of processing 1,200 requests per minute.

<details>
  <summary>Show Answer</summary>
  **Answer:** Throughput.  
  *Explanation:* Throughput measures the volume of work (requests processed) over a given period of time.
</details>

---

### Question 3: Process vs. Thread

**Scenario:**  
An instance of a running program with its own isolated memory space.

<details>
  <summary>Show Answer</summary>
  **Answer:** Process.  
  *Explanation:* A process is a self-contained execution environment with its own virtual memory.
</details>

---

### Question 4: Process vs. Thread

**Scenario:**  
A lightweight unit of execution that shares memory with other units within the same program.

<details>
  <summary>Show Answer</summary>
  **Answer:** Thread.  
  *Explanation:* Threads run within a process and share the same memory space.
</details>

---

### Question 5: I/O Request

**Scenario:**  
An application calls `read()` to fetch data from disk, and the thread is paused until the data is available.

<details>
  <summary>Show Answer</summary>
  **Answer:** This is an I/O request in blocking mode.  
  *Explanation:* The thread is suspended while waiting for the external resource (disk) to provide data.
</details>

---

### Question 6: CPU-Bound vs. I/O-Bound Workloads

**Scenario:**  
A server spends most of its time waiting for responses from a remote database.

<details>
  <summary>Show Answer</summary>
  **Answer:** I/O-bound.  
  *Explanation:* The performance is limited by waiting on external I/O (database responses), not by CPU speed.
</details>

---

### Question 7: CPU-Bound vs. I/O-Bound Workloads

**Scenario:**  
A function performs intensive mathematical calculations (e.g., recursive Fibonacci) with no waiting on external data.

<details>
  <summary>Show Answer</summary>
  **Answer:** CPU-bound.  
  *Explanation:* The workload is limited by the processor’s ability to perform computations.
</details>

---

### Question 8: Concurrency Methods

**Scenario:**  
A system handles many simultaneous network connections using a single event loop.

<details>
  <summary>Show Answer</summary>
  **Answer:** Asynchrony.  
  *Explanation:* The event loop allows non-blocking I/O so that tasks overlap in time without multiple threads.
</details>

---

### Question 9: Concurrency Methods

**Scenario:**  
A Java application uses a thread pool to process incoming HTTP requests concurrently.

<details>
  <summary>Show Answer</summary>
  **Answer:** Multithreading (and possibly parallelism if threads run simultaneously on multiple cores).  
  *Explanation:* The thread pool enables multiple threads to process requests concurrently, and on a multicore machine, these threads may ru

---

[<-Back](Part-2-Home) [Next->](Concurrency)
