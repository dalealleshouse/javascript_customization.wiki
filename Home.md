# JavaScript Deep Dive (Part 1)

Everything you've always wanted to know about JavaScript but were afraid to ask.

---

[Next](Origin)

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
