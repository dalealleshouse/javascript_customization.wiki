# JavaScript Concurrency

- JavaScript is Single-Threaded (Kinda)

  - The main JavaScript execution (i.e., the call stack) runs on a single
    thread.
  - Modern engines use background threads for tasks like garbage collection
    or JIT compilation, user code executes sequentially on the main thread.

- Host Environments Provide Additional Concurrency

  - JavaScript hosts (such as browsers and Node.js) include multiple threads to
    handle tasks like I/O, event dispatching, and rendering.
  - These additional threads allow the environment to offload blocking
    operations and manage asynchronous events, ensuring that the main thread
    remains responsive.

- From a Developer's Vantage Point

  - JavaScript appears to be single-threaded, which simplifies reasoning about
    code.
  - However, the host environment leverages the language to provide asynchronous
    operations through mechanisms like the event loop.

---

[<-Back](Concurrency) [Next->](JavaScript-Event-Loop)
