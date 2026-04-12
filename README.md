# JavaScript Developer Portfolio — Core Concepts

> A production-quality reference codebase demonstrating modern JavaScript proficiency across 7 core topics. Every file is written to the standard expected in professional frontend and fullstack engineering roles.

---

## About Me

I'm a JavaScript developer with hands-on experience building real-world applications using modern ES2020+ syntax, async patterns, and object-oriented design. This repository showcases my fluency in the language fundamentals that matter most on the job.

**Open to:** Frontend, Fullstack, and Node.js roles  
**Contact:** [your.email@example.com](mailto:your.email@example.com)  
**Portfolio:** [yourportfolio.com](https://yourportfolio.com)  
**LinkedIn:** [linkedin.com/in/yourhandle](https://linkedin.com/in/yourhandle)

---

## What's in This Repository

| # | File | Skills Demonstrated |
|---|------|---------------------|
| 01 | [`01_variables.js`](./01_variables.js) | `var` / `let` / `const`, primitives, type coercion, destructuring, template literals |
| 02 | [`02_functions.js`](./02_functions.js) | Arrow functions, closures, higher-order functions, memoization, IIFE, rest/spread |
| 03 | [`03_arrays.js`](./03_arrays.js) | `map`, `filter`, `reduce`, `sort`, `flat`, `flatMap`, chaining, `Array.from` |
| 04 | [`04_objects.js`](./04_objects.js) | Spread/merge, optional chaining (`?.`), nullish coalescing (`??`), `Object.*` methods, getters/setters |
| 05 | [`05_async.js`](./05_async.js) | Promises, `async/await`, `Promise.all`, `Promise.allSettled`, `Promise.race`, async generators, fetch wrapper with timeout + abort |
| 06 | [`06_classes.js`](./06_classes.js) | Private fields (`#`), static members, inheritance, mixins, abstract-like patterns |
| 07 | [`07_error_handling.js`](./07_error_handling.js) | Custom error classes, try/catch/finally, async error handling, Result pattern |

---

## Why This Code Stands Out

### Clean, Modern Syntax
All code uses ES2020+ features — private class fields, optional chaining, nullish coalescing, `Promise.allSettled`, and `BigInt` — reflecting current industry standards, not outdated practices.

### Production Patterns, Not Textbook Examples
Each file goes beyond the basics to demonstrate patterns used in real codebases:

- **Memoization** (`02_functions.js`) — caching expensive function results with a `Map`
- **Fetch wrapper with AbortController** (`05_async.js`) — timeout handling exactly as used in production APIs
- **Custom error hierarchy** (`07_error_handling.js`) — `ValidationError`, `NetworkError` extending a base `AppError`, with error codes and timestamps
- **Mixins** (`06_classes.js`) — composing `Serializable` and `Timestamped` behaviour without deep inheritance chains
- **Result pattern** (`07_error_handling.js`) — avoiding exceptions for expected failures, returning `{ ok, value, error }`

### Well-Commented and Readable
Every concept is annotated with inline comments explaining the *why*, not just the *what* — the same standard expected in a professional team environment.

---

## How to Run

**Requirements:** Node.js v18+

```bash
# Clone the repo
git clone https://github.com/your-username/js-basics.git
cd js-basics

# Run any file
node 01_variables.js
node 05_async.js
```

No dependencies, no build step. Every file runs with plain Node.js.

---

## Skills Summary

```
Language        JavaScript (ES2020+)
Paradigms       Functional, Object-Oriented, Asynchronous
Key Concepts    Closures · Prototypes · Event Loop · Promises · Generators
Patterns        Memoization · Mixins · Result type · Factory · Abstract base class
Environment     Browser · Node.js v18+
```

---

## What I Build

- REST API integrations with proper error handling and retries
- Reusable utility libraries (array helpers, async wrappers, validators)
- Component-based UIs using vanilla JS or frameworks built on these fundamentals
- Node.js backend services with async/await throughout

---

## License

MIT — free to use, learn from, and share.

---

*If you're hiring a JavaScript developer who writes clean, maintainable, modern code — let's talk.*

