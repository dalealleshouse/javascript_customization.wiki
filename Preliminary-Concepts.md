# Preliminary Concepts

- Processes: An instance of a running program, isolated memory space.
- Threads: Lightweight concurrency within a process, share memory, can run truly
  parallel.
- I/O Request: When a thread needs data from an external resource (disk, network,
etc.), it issues an I/O request. The OS will pause that thread until the data is
available, then resume it — freeing the CPU to handle other tasks in the
meantime.

---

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

## Takeaway

- A single process can have Many Threads

Processes: “An instance of a running program, isolated memory space.”
Threads: “Lightweight concurrency within a process, share memory, can run truly parallel.”

I/O Request: When a thread needs data from an external resource (disk, network,
etc.), it issues an I/O request. The OS will pause that thread until the data is
available, then resume it — freeing the CPU to handle other tasks in the
meantime.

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
