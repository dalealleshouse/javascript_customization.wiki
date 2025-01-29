# What is JavaScript?

Everything you've always wanted to know about JavaScript but were afraid to ask.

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
    - MS moved to V8, but this is still open source and being maintained.
  - Hermes, QuickJS, Ducktape, JerryScript, and XS - various embedded applications
  - To name only a few

- A JavaScript engine typically handles all aspects of turning raw JavaScript
  code into something that runs on your machine.

  - Lexing/Tokenisation - Splits text (code) into meaningful tokens
  - Parsing - Build an AST(Abstract Syntax Tree), or in-memory representation
    of the code’s syntax and hierarchy
  - Converts the AST to bytecode (or machine code) and then executes it, often
    using an interpreter or a just-in-time (JIT) compiler.

- Other Functions of an Engine
  - Memory Management and Garbage Collection
    - This applies to the user's JavaScript code, and the engine's own internal
      structure.
    - Does **not** apply to the embedding application’s memory.
  - Built-In APIs & Standard Objects
    - Array, Object, Math, etc...
  - Integration Points
    - Offers native functions for interoperation between JS and other languages.
    - In most real-world usage (Node.js, browsers, etc.), an external **event
      loop** is provided by the host environment.

## Engine Demo

- See `engine_demo` code
  - Add `vibetime` global function to the JS language.
  - interpreted vs. Compiled language
