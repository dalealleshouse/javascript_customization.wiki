# JavaScript Concurrency

- JavaScript Engines are Single-Threaded (Kinda)

  - The main JavaScript execution (i.e., the call stack) runs on a single
    thread.
  - Modern engines use background threads for tasks like garbage collection
    or JIT compilation, user code executes sequentially on the main thread.
  - "Worker Threads" provide a means for background threads, but that's beyond
    the scope of this talk.

- From a Developer's Vantage Point

  - JavaScript is single-threaded, which simplifies reasoning about code.

- Host Environments Provide Additional Concurrency

  - JavaScript hosts (such as browsers and Node.js) include multiple threads to
    handle tasks like I/O, event dispatching, and rendering.
    - These additional threads allow the environment to offload blocking
      operations and manage asynchronous events, ensuring that the main thread
      remains responsive.
  - The host environment leverages language features to provide **asynchronous
    operations** through an **event loop**.

---

[<-Back](part-2/Concurrency) [Next->](part-2/JavaScript-Event-Loop)
