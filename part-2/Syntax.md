# Syntax

JavaScript asynchronous operations can be confusing because of the way the
syntax has evolved.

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

  > Brief Aside:  
  > Dale had a brief moment of fame when he wrote this code that fixed a
  > major oversight with combining synchronous and asynchronous code.
  >
  > <https://github.com/dalealleshouse/Dea.Utilities/blob/master/Dea.Utilities/Async/ExclusiveSynchronizationContext.cs>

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
> All of these do the exact same thing, all deviations are purely syntactical.

---

[<-Back](part-2/JavaScript-Event-Loop) [Next->](part-2/Event-Loop-Demo)
