# Concurrency

Handling multiple tasks in overlapping time periods, _not necessarily_ at the
exact same moment.

- Types of concurrency

  - Multithreading - One task, multiple threads

    - Involves running tasks concurrently using multiple threads.
    - Threads share the same memory and resources, allowing tasks to run in true
      parallel on multicore systems, or to be time-sliced on a single core.
    - Suitable for CPU-bound workloads where work is divisible.

  - Asynchrony - Multiple tasks, one thread

    - Involves handling multiple tasks in a single thread by using non-blocking
      I/O and an event loop.
    - Instead of the thread sleeping while waiting for I/O (or external
      operations) to complete, it continues executing other tasks and is notified
      when the I/O operation finishes.
    - Suitable for IO-Bound workloads.

      ```mermaid
      ---
      title: Simplified Non-Blocking I/O with Event Loop
      ---
      flowchart TD
          subgraph KS[Kernel Space]
              B[Kernel receives I/O request]
              D{Data available?}
              E[Return data]
              F[Return EAGAIN]
              G[Data arrives later]
              H[OS signals FD ready]
          end

          subgraph US[User Space]
              A[App makes non-blocking I/O request]
              P[Event Loop epoll/select]
              R[App reads & consumes data]
          end

          A --> B
          B --> D
          D -- Yes --> E
          D -- No --> F
          F --> P
          H --> P
          P --> R
          E --> R
      ```

## Pop Quiz

1. You're writing a web API application that primarily handles database and
   network requests. What type of concurrency is most appropriate for this
   scenario?

    <details>
      <summary>Show Answer</summary>
      Asynchrony - The web API workloads are I/O-bound. Using an asynchronous,
      event-driven model avoids blocking threads while waiting for I/O
      operations (e.g., database calls), which improves overall throughput.
    </details>

1. True or False - Asynchrony is the best way to reduce latency in a web API
   application.

    <details>
      <summary>Show Answer</summary>
      False - Asynchrony will increase throughput, but not latency.
    </details>

## Bonus Content

- [Amdahl's Law](part-2/Amdahls-Law)
- [Common Misconceptions](part-2/Common-Misconceptions)

---

[<-Back](part-2/Preliminary-Concepts) [Next->](part-2/JavaScript-Concurrency)
