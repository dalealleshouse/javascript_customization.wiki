# Preliminary Concepts

- Process
  - An instance of a running program, isolated memory space.
- Thread
  - Lightweight concurrency within a process, share memory, can run truly
    parallel.
- I/O Request
  - A call for data from an external resource (disk, network, etc.).

---

- Concurrency
  - Handling multiple tasks in overlapping time periods, not necessarily at the
    exact same moment.
- Synchronous
  - Execution in a strict step-by-step fashion, where each operation must finish
    before the next begins. In a synchronous flow, the caller typically waits for
    a function to return before moving on.
- Latency
  - The time (delay) it takes for a single operation or request to complete,
    measured from the moment it’s initiated until the result is returned. Low
    latency means quick responses for individual tasks, whereas high latency
    indicates slower response times.
- Throughput

  - The volume of work a system can handle over a given time (e.g., requests per
    second, tasks completed per minute).
  - Types of concurrency

    - Multithreading - Using multiple threads within one or more processes,
      allowing tasks to run in truly parallel on multicore systems or be
      time-sliced on a single core.
    - Asynchrony - A concurrency technique allowing tasks to proceed without
      blocking on slow operations. The thread (or threads) can do other work while
      the system notifies them when I/O or external processes complete. YOU WILL
      NEVER DECREASE LATENCY WITH ASYNCHRONY!

- Common Misconceptions
  - Concurrency == Parallelism - FALSE!
    Parallel tasks execute on separate CPU cores simultaneously while concurrent
    tasks may time slice.
  - Parallelizing tasks reduces latency - FALSE!
    Technically, this is true in very specific scenarios. Amdahl's law indicates
    that there is overhead associated with combining the results of computations.
    Therefore, synchronous computation will always yield fewer processor cycles
    and in some cases the join expense is greater than the clock time saved by
    parallelism.
  - Asynchronous tasks execute faster - FALSE!
    The overhead associated with thread scheduling is non-zero, therefore,
    synchronous tasks are ALWAYS faster as measured by a clock. The only advantage
    to asynchrony is throughput.

---

In **blocking** mode, the thread is paused until data arrives; in
**non-blocking** mode, the call returns immediately if no data is ready, letting
the thread continue other work.

## Process

- **Definition**: A **process** is an instance of a running program. Each
  process has its own **memory space**, system resources (file descriptors,
  sockets, etc.), and at least one thread of execution.
- **Isolation**: Processes are isolated from each other at the operating
  system level, which helps with security and stability.
- **Communication**: Inter-process communication (IPC) mechanisms (pipes,
  sockets, shared memory, etc.) are typically used when processes need to
  coordinate or exchange data.

## Thread

- **Definition**: A **thread** is a sequence of executable instructions within
  a process. Multiple threads can run concurrently within the same process,
  sharing the same **memory** and resources.
- **Lightweight**: Threads are often called “lightweight processes” because
  creating/terminating threads is usually cheaper than full processes.
- **Shared Memory**: Since all threads in a process share the same address
  space, they can directly access the same data. This can improve performance
  but also introduces the possibility of **race conditions** and the need for
  synchronization (locks, atomics, etc.).

- Blocking IO Call

  1. System Call

     - Your user-space thread calls a function like read().
     - The CPU switches from user mode to kernel mode, and the kernel begins
       handling your request.

  1. Kernel Prepares Request

     - The kernel verifies arguments (e.g., file descriptors), sets up data
       structures, and instructs the relevant device driver to start the I/O
       operation if the data isn't already in a buffer.

  1. Thread Goes to Sleep

     - Because it’s a blocking call, the kernel suspends your thread, placing
       it on a wait queue.
     - This frees the CPU core to run other threads or processes while the I/O
       operation is in progress.

  1. I/O Completion & Wake-Up

     - When the device driver or hardware signals that data is ready (often
       via an interrupt), the kernel copies the data to your process’s buffer.
     - The kernel then wakes up the suspended thread, marking it as ready to run
       again.

  1. Return to User Space
     - The CPU switches your thread back from kernel mode to user mode, returning
       from the read() call.
     - Your thread now has the data and continues execution in user space.

```mermaid
flowchart TB
    A[User Thread Calls read in User Mode] --> B((Switch to Kernel Mode))
    B --> C{Is data ready?}
    C -- Yes --> D[Copy data to user buffer]
    C -- No --> E[Put user thread to sleep]
    E --> F[Wait for I/O completion interrupt]
    F --> D
    D --> G((Return from read in User Mode))
    G --> H[Thread continues execution]
```

- Non Blocking IO Call

1. Immediate Return

   - Your user-space thread calls read() (or another I/O function) on a file
     descriptor flagged non-blocking.
   - The kernel checks if data is immediately available.

1. If Data Is Ready

   - The kernel copies data to your process buffer (just like blocking I/O) and
     returns the number of bytes read.
   - Your thread never goes to sleep; it continues execution uninterrupted.

1. If Data Is Not Ready

   - Instead of putting your thread to sleep, the kernel immediately returns
     with an error code (often EAGAIN or EWOULDBLOCK) indicating no data is
     currently available.
   - Your thread is free to do other work and will not block waiting for data.

1. Waiting Externally (Often with select, poll, or epoll)

   - If you truly need to know when data arrives, you typically use a
     multiplexing call like poll/epoll (Linux) or select (POSIX).
   - These calls can block or wait until the kernel notifies you that the file
     descriptor is “ready,” at which point a non-blocking read() will succeed.

1. No Thread Suspension

   - Crucially, the OS doesn’t suspend your thread when data isn’t available
     (unlike in blocking I/O). This means your code remains in control and can handle
     other tasks or check other descriptors.

```mermaid
flowchart TB
    A[Thread calls read\non a non-blocking FD] --> B((Kernel Mode))
    B --> C{Data ready?}
    C -- Yes --> D[Copy data to buffer,\nreturn bytes read]
    C -- No --> E[Return EAGAIN/\nEWOULDBLOCK]
    D --> F((User Mode: got data))
    E --> F((User Mode: no data yet))
    F --> G[Thread does other work\nor checks readiness\n-e.g., poll/epoll]
    G --> H{OS signals\ndata arrival?}
    H -- Yes --> A
    H -- No --> G
```
