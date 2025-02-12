# JavaScript Deep Dive (Part 2)

More than you ever wanted to know about the JavaScript event loop.

Follow Along:

![QR Code](qr-wiki.png)

## Agenda

- [Preliminary Concepts](Preliminary-Concepts)
  - Processes, Threads, and IO Requests
  - Concurrency
    - Asynchrony
    - Multi-Threading
      - Amdahl's law
- Two Types of Load
  - IO Bound
  - CPU Bound
    - NEVER execute CPU bound work on a web server
- Performance Optimization
  - Benchmarks
  - Metrics
- [JavaScript Event Loop](JavaScript-Event-Loop)
  - Asynchrony optimized for IO Bound Loads
- [Event Loop Demo](Event-Loop-Demo)
  - Implement an event loop on top of QuickJS
    - Create a `setTimeout` function
    - Process microtasks in the event loop
  - Promises
  - `async`/`await`

---

[Next->](Threads)
