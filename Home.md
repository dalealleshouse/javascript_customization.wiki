# JavaScript Deep Dive

Everything you've always wanted to know about JavaScript but were afraid to ask.

[Next](Origin)

## Origin

- Created by Brendan Eich at Netscape in 1995

  - Developed in around 10 days for integration into Netscape Navigator
    - Many sources site this is as the primary reason for the language's quirks
      and inconsistencies (hoisting, prototypical inheritance, etc... DAMN YOU Brendan!!)
  - Tight timeline was necessary for a trade show demo

## What's In a Name

- Originally Named “Mocha,” Then “LiveScript”

- Riding the Java Hype

  - Netscape partnered with Sun Microsystems (creator of Java).
  - They changed “LiveScript” to “JavaScript” to piggyback on Java’s booming
    popularity, even though the two languages have very different designs and
    purposes.
  - JavaScript has no common relation to Java other than the name. You gotta
    love marketing.

- ECMAScript

  - In 1997, Netscape submitted JavaScript to Ecma International to create a
    formal standard for browser scripting. This led to ECMA-262, which defines
    the core language as “ECMAScript.”
  - ECMAScript is the formal name for the standardized language specification.

- Pedantically speaking, JavaScript doesn't exist

  - The name JavaScript is a trademark of Oracle Corporation, which acquired
    Sun Microsystems in 2010.
  - Regardless, JavaScript is the widely used colloquial name.

- Interesting Aside

  - Microsoft created a JavaScript variant called JScript for Internet
    Explorer due to trademark issues around “JavaScript.”

## What's a Standard?

- Read it yourself: <https://ecma-international.org/publications-and-standards/standards/ecma-262/>
- It's a formal specification that defines the language's syntax, types, and
  behavior.
- In short, it's nothing more than a document, ECMA does not produce software.
- It serves as the primary reference for JavaScript _ENGINE_ implementers to
  ensure consistent behavior.

## What's an Engine?

- Popular JS Engines

  - V8 - Google
  - SpiderMonkey - Mozilla
  - JavaScriptCore (JSC) - Apple
  - Chakra & ChakraCore - Microsoft
    - MS moved to V8
    - Open source on GitHub and in maintenance mode, but not actively developed
      for new features.
  - Hermes, QuickJS, Ducktape, JerryScript, and XS - various embedded applications
  - To name only a few

- A JavaScript engine typically handles all aspects of turning raw JavaScript
  code into something that runs on your machine.

  - **Lexing/Tokenisation** - Splits text (code) into meaningful tokens
  - **Parsing** - Build an AST(Abstract Syntax Tree), or in-memory representation
    of the code’s syntax and hierarchy
  - **Compilation** - Converts the AST to bytecode (or machine code)
  - **Execution** - Interpreting or JIT-compiling and executing the bytecode

- Other Functions of an Engine

  - Memory Management and Garbage Collection
    - Manages JS object lifetimes and engine internals, but **not** the host
      application’s memory
  - Built-In APIs & Standard Objects
    - Implements `Array`, `Object`, `Math`, etc., as defined by ECMAScript
  - Integration Points
    - Provides native hooks for embedding in other languages/applications.

- What Engines Do _Not_ Do

  - Higher-level features like a console, file system access, or networking.
  - JavaScript’s async behavior relies on an **event loop**, which the _host
    environment_ (browser, Node.js, etc.) provides.
  - Engines run within a “sandbox” by default—ideal for embedding in
    applications that want to expose only certain functionality.

## Engine Demo

> **⚠️ Warning:**  
> This project is intended **solely for demonstration purposes** and does
> **not** constitute production-ready code. ...

- See `engine_demo` code
  - Add `vibetime` global function to the JS language.
  - Interpreted vs. Compiled language
  - Hoisting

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
