# Common Misconceptions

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
