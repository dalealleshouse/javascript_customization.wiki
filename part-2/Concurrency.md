# Concurrency

Handling multiple tasks in overlapping time periods, _not necessarily_ at the
exact same moment.

- Types of concurrency

  - Multithreading - One task, multiple threads

    - Involves running tasks concurrently using multiple threads.
    - Threads share the same memory and resources, allowing tasks to run in true
      parallel on multicore systems, or to be time-sliced on a single core.
    - Suitable for CPU-bound workloads where work is divisible.

    > **Quick Aside**
    >
    > **Amdahl's Law**: The maximum speedup of a program is limited by the
    > serial fraction of the program.
    >
    > **Practical Implications:**
    >
    > 1. Overhead—such as thread creation, synchronization, and combining
    >    results—contribute to the serial portion of a program.
    > 2. Said overhead reduces the effective speedup achievable through
    >    parallelism.
    > 3. The expense of coordinating and joining parallel tasks can easily be
    >    greater than the clock time saved by parallelism.
    >
    > Multithreading is not a silver bullet, use it with caution.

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

## Common Misconceptions

- Parallelizing tasks reduces latency - SOMETIMES...
  - There is overhead associated with combining the results of computations.
  - **Synchronous computation will always yield fewer overall processor
    cycles**.
  - In some scenarios, parallelism may yield a lower overall clock time.
- Asynchronous tasks execute faster - FALSE!
  - There is overhead associated with context switching, scheduling, and managing
    callbacks.
  - **Synchronous tasks are ALWAYS faster as measured by a clock**.
  - In a web server context, **the only advantage to asynchrony is throughput**.
  - In a UI context, the advantage is keeping the UI responsive.
- Asynchrony provides the same benefits on all platforms – FALSE!
  - There are significant differences between single-threaded event loop
    environments (like Node.js or browsers) and multithreaded server environments
    (such as those in Java, C#, or even Python).
  - In **single-threaded event loops**, asynchrony is essential to handle
    multiple concurrent requests, as the thread must never block while waiting on
    I/O. Asynchrony is valuable with as few as 2 concurrent requests.
  - **Multithreaded systems** typically assign one thread per request, so
    blocking is manageable. Once the number of concurrent requests nears the
    thread pool limit (often around 50), extra requests must wait, making
    asynchronous I/O advantageous.
    - With each user making one request every 10 seconds and each request taking
      1 second, about 10% of users are active at any given moment. This means that
      **500 users would generate roughly 50 concurrent requests**.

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

---

[<-Back](Preliminary-Concepts) [Next->](JavaScript-Concurrency)
