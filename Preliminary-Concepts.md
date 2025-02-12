# Preliminary Concepts

- Process

  - **Definition**: A **process** is an instance of a running program. Each
    process has its own **memory space**, system resources (file descriptors,
    sockets, etc.), and at least one thread of execution.
  - **Isolation**: Processes are isolated from each other at the operating
    system level, which helps with security and stability.
  - **Communication**: Inter-process communication (IPC) mechanisms (pipes,
    sockets, shared memory, etc.) are typically used when processes need to
    coordinate or exchange data.

- Thread

  - **Definition**: A **thread** is a sequence of executable instructions within
    a process. Multiple threads can run concurrently within the same process,
    sharing the same **memory** and resources.
  - **Lightweight**: Threads are often called “lightweight processes” because
    creating/terminating threads is usually cheaper than full processes.
  - **Shared Memory**: Since all threads in a process share the same address
    space, they can directly access the same data. This can improve performance
    but also introduces the possibility of **race conditions** and the need for
    synchronization (locks, atomics, etc.).

- **Parallelism**: Execution of multiple tasks at the same time on separate CPU
  cores.
- **Concurrency**: Structuring a program to handle multiple tasks that can make
  progress in overlapping time periods, but not necessarily simultaneously.

---

- CPU-Bound vs. I/O-Bound Work

  - **CPU-Bound**:

    - Workload limited by **CPU processing**. Examples include large mathematical
      computations, video encoding, or heavy data transformations in memory.
    - If these tasks run in a single-threaded event loop, they can block other
      tasks until they finish.
    - Multithreading or parallelism can help speed up CPU-bound workloads by using
      multiple cores.

  - **I/O-Bound**:
    - Workload limited by **input/output** operations—such as network requests,
      disk reads, or database queries.
    - Typically involves waiting on external resources rather than doing constant
      CPU work.
    - Asynchronous/event-driven models shine here, letting other tasks proceed
      while waiting for I/O to complete.

- Concurrency

  - **Definition**: **Concurrency** means dealing with multiple tasks in
    overlapping time periods, which does not necessarily imply parallel execution
    on multiple CPU cores.

  - **Multithreading**

    - Uses multiple threads to handle tasks concurrently within one or more
      processes.
    - Can achieve **true parallelism** on multicore CPUs, but requires careful
      synchronization to avoid data races.
    - Common in languages like Java, C#, or C++ for high-performance server
      applications.

  - **Asynchrony**

    - Often single-threaded, using **non-blocking I/O** and an **event loop** to
      handle tasks one at a time.
    - Tasks (like network requests) don’t block the thread; the OS notifies the
      application when data is ready, and a callback or promise is invoked.
    - **JavaScript** (in browsers or Node.js) is a prime example, using an event
      loop plus callbacks/promises/`async`/`await` to handle concurrency.

  - Asynchrony vs. Multithreading

    - **Multithreading**

      - Multiple threads can literally run simultaneously on multiple CPU cores,
        each potentially blocking or proceeding independently.
      - Requires careful synchronization (mutexes, locks) to avoid inconsistent
        state.

    - **Asynchrony** (Event Loop)
      - One thread cycles through tasks, waiting for I/O readiness or timers.
      - Fewer data races since shared state is not simultaneously accessed from
        multiple threads, but any CPU-heavy task will block the entire loop.

---

## How This Relates to JavaScript Engines

- **JavaScript** typically uses a **single-threaded, event-driven** model.
- **Concurrency** is achieved by **non-blocking I/O** and scheduling
  tasks/callbacks in an **event loop**.
- **Under the Hood**: Browsers and Node.js might use additional threads for I/O
  operations or rendering, but JavaScript code itself sees a single-threaded
  environment.

## Why These Concepts Matter

- **Performance**: Understanding concurrency vs. parallelism helps optimize
  CPU-bound vs. I/O-bound tasks.
- **Safety**: Thread-based concurrency requires synchronization; event loops
  avoid many synchronization pitfalls but can block if a single task is too large.
- **Architecture Choices**: Whether to use multiple processes, threads, or async
  event loops affects how you design and scale applications.
