# JavaScript Deep Dive (Part 2)

More than you ever wanted to know about the JavaScript event loop.

Follow Along:

![QR Code](qr-wiki.png)

## Agenda

- [History](History)
- [Preliminary Concepts](Preliminary-Concepts)
- [Concurrency](Concurrency)
  - Asynchrony, Multi-Threading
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

## History

- **Callbacks**  
  Historically, asynchronous programming in JavaScript was accomplished
  primarily via callbacks—a style that sometimes led to what is known as "callback
  hell."

  ```typescript
  function simulateCallback(callback) {
    setTimeout(() => {
      callback("result");
    }, 1000);
  }

  // Usage:
  function processCallback(result) {
    console.log("Callback:", result);
  }

  simulateCallback(processCallback);
  ```

- **Promises (ECMAScript 2015 / ES6)**  
  In ECMAScript 2015, the native `Promise` object was introduced, providing a
  cleaner way to handle asynchronous operations. Before this, many libraries—such
  as Q and RSVP—offered promise implementations.

  ```typescript
  function simulatePromise() {
    return new Promise((resolve) => {
      setTimeout(() => resolve("result"), 1000);
    });
  }

  // Usage:
  simulatePromise().then((result) => {
    console.log("Promise:", result);
  });
  ```

- **Async/Await**  
   Microsoft introduced the `async`/`await` keywords in C# 5.0 in 2012 to
  simplify asynchronous programming. This syntax was later adopted into ECMAScript
  in 2017 (ES8), providing a more linear and readable way to work with promises.

  ```typescript
  async function simulateAsync() {
    const result = await new Promise((resolve) => {
      setTimeout(() => resolve("result"), 1000);
    });
    console.log("Async/Await:", result);
  }

  // Usage:
  simulateAsync();
  ```

> NOTE:  
> All of these do the exact same thing, the only changes were syntax

---

[Next->](Preliminary-Concepts)
