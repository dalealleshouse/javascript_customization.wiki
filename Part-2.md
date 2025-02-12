# Event Loop

## Event Loop Demo

> **⚠️ Warning:**  
> This project is intended **solely for demonstration purposes** and does
> **not** constitute production-ready code. ...

- See `event_loop_demo` code
  - Create a `setTimeout` function that mimics the browser's behavior
  - Process microtasks in the event loop

---

Everything below this line is random notes, it must be cleaned up

## What's an Event Loop?

- The most common cause of JavaScript developer confusion is asynchrony and
  event loops by extension.
- A few facts:

  - Asynchrony in JS is fundamentally different than in common web platforms.

    - **Java/C#**

      - Use **thread pools** for concurrency.
      - Multiple threads can run in parallel, so you manage synchronization
        (locks, atomics, etc.) to avoid data races.

    - **Python**

      - **Multi-Process & Thread Pools**: Web servers like Gunicorn, uWSGI often
        spawn multiple processes or threads. The **GIL** (Global Interpreter Lock)
        limits true parallel CPU-bound code in a single process, but multi-process
        architecture or extension modules can bypass it.
      - **Event Loops** (`asyncio`, Twisted, etc.): For I/O-bound concurrency,
        Python’s async frameworks provide a single-threaded event loop, similar to
        JavaScript’s approach with callbacks or `async/await`.

    - **Go**

      - Relies on **goroutines** + a **runtime scheduler**.
      - Goroutines are lightweight threads managed by the Go runtime, each
        capable of blocking independently without stalling other goroutines.
      - The runtime multiplexes them onto a pool of OS threads behind the scenes.
        Developers don’t manually manage threads or an explicit event loop.

    - **Rust**

      - **No built-in runtime** for concurrency by default, but popular libraries
        like **Tokio** provide an async runtime with an **event loop** + futures.
      - For parallel tasks, Rust encourages **safe multithreading** with strict
        ownership rules to prevent data races at compile time.
      - Developers can choose an async approach (single-threaded event loop or
        multi-threaded executor) or a more classic multi-thread approach.

    - **C/C++**

      - Traditionally rely on **OS threads** or libraries (pthreads, std::thread)
        for concurrency.
      - Event loops can be implemented with libraries like **libuv** (Node’s I/O
        layer), **Boost.Asio**, or custom solutions.
      - No built-in single concurrency model—very flexible but requires careful
        manual management.

    - **JavaScript**
      - Typically **single-threaded** with an **event loop**.
      - Asynchronous tasks queue callbacks (or `async/await`), which the loop
        processes one at a time.
      - No direct thread management in standard JS—browsers and Node.js rely on
        an event loop plus background I/O threads under the hood.

- Many developers come from languages (Java, C#, Python with threads) where
  **true parallelism** is common. They expect concurrency to mean multiple
  threads running simultaneously.
- JavaScript’s **single-threaded event loop** model decouples I/O from the main
  thread, so you don’t generally see concurrency issues like data races—but you
  do see confusion around callback order, microtasks vs. macrotasks, and blocking
  vs. non-blocking code.
- Recognizing that JavaScript is _asynchronous but not parallel_ (in a
  single-thread scenario) is crucial. Node.js or browsers handle I/O in
  background threads, but user code runs in the main loop, one task at a time.

In short, **asynchrony** in JavaScript is implemented via **an event loop**,
whereas other languages might rely on **thread pools**, **goroutine
schedulers**, or **async runtimes**. Understanding these differences helps
developers adapt to each environment’s concurrency sty

- JavaScript engines (like V8) only parse, compile, and execute code. They do
  **not** manage timers, I/O, or scheduling on their own.
- In browsers, the **DOM** and internal loop handle tasks like `setTimeout`,
  user events, and network responses.
- In **Node.js**, the **libuv** library implements a similar event loop for
  timers, file I/O, network events, etc.

- **Provided by the Host Environment**

  - **Queue + Dequeue Model**

    - Tasks (like callbacks) are queued by timers, network events, or user
      actions. The event loop continuously checks this queue and executes the
      next pending task.

  - **Asynchronous Magic**

    - This loop-based design is why JavaScript can do **non-blocking I/O**
      with callbacks (or `async/await`) while still running in a single thread
      of execution.

  - **Microtasks & Macrotasks**
    - ECMAScript specifies concepts like **microtasks** (e.g., promises) which
      run on a special queue processed after the current task but before the
      next. This ensures certain consistency guarantees around promise
      resolution.
