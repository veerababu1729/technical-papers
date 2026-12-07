# Asynchronous JavaScript and Promises: A Beginner’s Technical Paper

_A step-by-step guide from how JavaScript runs code to mastering Promises_

## Abstract

JavaScript can only do one thing at a time, yet web pages fetch data, play animations and respond to clicks all at once. This paper explains how that works. We start with how JavaScript executes code, then look at synchronous vs asynchronous code, browser APIs and the event loop. Next we see why callbacks cause problems (callback hell and inversion of control) and how Promises solve them. Finally we cover promise chaining, error handling, promisification and the six main Promise helper functions.

## How to read this paper

The sections build on each other. Parts 1 to 5 are the foundation (how the engine works). Parts 6 onward are about Promises. Do not skip the foundation: Promises only make sense once you understand the event loop.

---

# Part 1: How JavaScript Executes Code

## 1.1 JavaScript is single-threaded

JavaScript has **one thread of execution**, which means it can run **one line of code at a time**, in order, from top to bottom. Think of a cashier who serves exactly one customer at a time.

## 1.2 The Execution Context

When you run a JavaScript file, the engine creates a **Global Execution Context (GEC)**. Think of it as a big box in which your code is prepared and run. It has two phases:

1. **Memory creation phase:** The engine scans the code and sets aside memory for every variable and function. Variables declared with `var` get the value `undefined`. Functions are stored in full.
2. **Code execution phase:** The engine runs the code line by line and assigns real values.

```js
var x = 10;

function square(n) {
  return n * n;
}

var result = square(x);
console.log(result); // 100
```

In the memory phase: `x = undefined`, `square = function`, `result = undefined`. In the execution phase: `x` becomes 10, then `square(x)` is called.

Every time a function is called, a **new execution context** is created for it, with its own memory and execution phases. When the function returns, that context is thrown away.

## 1.3 The Call Stack

How does JavaScript keep track of all these contexts? With the **Call Stack**, a stack (last in, first out) of execution contexts.

- The Global Execution Context sits at the bottom.
- Calling a function **pushes** a new context on top.
- When a function finishes, its context is **popped** off.

```js
function a() {
  b();
}
function b() {
  c();
}
function c() {
  console.log("Hello");
}

a();
```

The stack grows like this: `Global` → `a` → `b` → `c`. After `c` prints, the stack shrinks back: `c` pops, then `b`, then `a`.

> **Key idea:** JavaScript can only run what is at the top of the call stack. Nothing else runs until the stack is free.

---

# Part 2: Synchronous vs Asynchronous Code

## 2.1 Synchronous code

Synchronous code runs **line by line, and each line waits for the previous one to finish**.

```js
console.log("Step 1");
console.log("Step 2");
console.log("Step 3");
// Step 1, Step 2, Step 3
```

This is predictable, but it has a serious weakness: if one step is slow (for example, downloading a file that takes 5 seconds), **everything else is blocked**, including clicks and scrolling. The page appears frozen.

## 2.2 Asynchronous code

Asynchronous code **starts a slow task and moves on without waiting**. When the task finishes, a piece of code (a callback) is run to handle the result. Think of ordering food at a restaurant: you place the order, sit down and chat, and the waiter brings the food when it is ready. You were not frozen at the counter.

```js
console.log("Start");

setTimeout(() => {
  console.log("Inside timeout");
}, 2000);

console.log("End");
// Start, End, Inside timeout (after 2 seconds)
```

|             | Synchronous                    | Asynchronous                         |
| ----------- | ------------------------------ | ------------------------------------ |
| Order       | Strictly line by line          | Result may arrive later              |
| Waiting     | Each step blocks the next      | Does not block                       |
| Typical use | Calculations, simple logic     | Network requests, timers, file reads |
| Risk        | Freezes the page on slow tasks | Harder to reason about order         |

---

# Part 3: Ways to Make Code Asynchronous

JavaScript itself has no built-in timer or network feature. Asynchronous behavior comes from the environment (the browser or Node.js). The common ways to write async code are:

1. **Timers:** `setTimeout` (run once later) and `setInterval` (run repeatedly).
2. **Event listeners:** run code when something happens, like a click.
3. **Network requests:** `XMLHttpRequest` (old) and `fetch` (modern).
4. **Callbacks:** pass a function to be called when a task completes.
5. **Promises:** an object that represents a future result (Part 6 onward).
6. **async/await:** a cleaner syntax built on top of Promises.

```js
// Timer
setTimeout(() => console.log("Runs once after 1s"), 1000);

// Event listener
document.getElementById("btn").addEventListener("click", () => {
  console.log("Button clicked");
});

// Network request with a promise-based API
fetch("https://api.example.com/users")
  .then((response) => response.json())
  .then((data) => console.log(data));
```

---

# Part 4: Web Browser APIs

If JavaScript is single-threaded, who actually waits for the timer or the network? The answer: **the browser does**.

A browser is much more than a JavaScript engine. It provides extra features, called **Web APIs**, that JavaScript can use. They are not part of the JavaScript language itself. Common ones:

| Web API                                   | What it does                            |
| ----------------------------------------- | --------------------------------------- |
| `setTimeout` / `setInterval`              | Timers                                  |
| `fetch` / `XMLHttpRequest`                | Network requests                        |
| DOM APIs (`document`, `addEventListener`) | Read and change the page, handle events |
| `localStorage`                            | Store data in the browser               |
| `Geolocation`                             | Get the user’s location                 |
| `console`                                 | Log messages                            |

When you call `setTimeout`, the JavaScript engine **hands the timer over to the browser** and immediately continues with the next line. The browser counts the time in the background. When the time is up, the browser hands the callback back to JavaScript (through the event loop, covered next).

> Node.js does the same job using its own built-in APIs (such as `fs` and `http`) instead of browser APIs.

---

# Part 5: The Event Loop

## 5.1 The parts

To understand how async code is executed, you need to know five pieces:

1. **Call Stack:** where JavaScript runs code, one thing at a time.
2. **Web APIs:** where the browser handles timers, network calls and events in the background.
3. **Callback Queue (Task Queue):** a waiting line for callbacks from timers and events.
4. **Microtask Queue:** a special waiting line for Promise callbacks (`.then`, `.catch`, `.finally`). It has **higher priority** than the callback queue.
5. **Event Loop:** a constantly running checker that moves callbacks from the queues onto the call stack.

## 5.2 The rule of the event loop

> The event loop checks: **"Is the call stack empty?"** If yes, it first moves all waiting microtasks to the stack, then moves one task from the callback queue. Then it checks again, forever.

## 5.3 Step-by-step example

```js
console.log("A");

setTimeout(() => console.log("B"), 0);

Promise.resolve().then(() => console.log("C"));

console.log("D");
```

**Output:** `A`, `D`, `C`, `B`

Why?

1. `console.log('A')` runs immediately and prints **A**.
2. `setTimeout` is handed to the browser. Even with 0 ms, its callback must go to the **callback queue**.
3. `Promise.resolve().then(...)` puts its callback in the **microtask queue**.
4. `console.log('D')` runs and prints **D**.
5. The call stack is now empty. The event loop checks the microtask queue first and runs **C**.
6. Then it takes the callback from the callback queue and runs **B**.

**Two lessons:** (1) `setTimeout(fn, 0)` does not run immediately; it runs only after all current synchronous code finishes. (2) Promise callbacks always run before timer callbacks.

---

# Part 6: Callbacks and Their Problems

A **callback** is a function you pass to another function, to be called later when work is done.

```js
function getUser(id, callback) {
  setTimeout(() => {
    callback({ id: id, name: "Asha" });
  }, 1000);
}

getUser(1, (user) => console.log(user.name));
```

Callbacks work well for one step. The trouble begins when steps depend on each other.

## 6.1 Callback hell

Suppose you must get a user, then their orders, then the details of the first order, then its shipping status. Each step needs the result of the previous one, so you nest callbacks:

```js
getUser(1, function (user) {
  getOrders(user.id, function (orders) {
    getOrderDetails(orders[0], function (details) {
      getShipping(details.id, function (status) {
        console.log(status);
      });
    });
  });
});
```

This shape is called **callback hell** or the **pyramid of doom**. Problems:

- **Hard to read:** the code drifts to the right with every level.
- **Hard to maintain:** adding or reordering a step means rewriting the nesting.
- **Hard to handle errors:** every level needs its own error check, and it is easy to forget one.

## 6.2 Inversion of control

When you pass a callback to someone else’s function, you **give up control** of your program. You trust that function to call your callback correctly. This is called **inversion of control**.

```js
payForOrder(order, function () {
  shipOrder(order); // you hope this is called exactly once
});
```

What if `payForOrder` (written by a third party):

- never calls your callback? The order is never shipped.
- calls it **twice**? The customer is charged and shipped twice.
- calls it too early or too late?
- calls it with the wrong arguments?

You have no way to guarantee any of this. Your important logic lives in code you do not control.

**Promises fix both problems:** they flatten nested code into a chain, and they give control back to you, because a promise can settle only **once**, and you attach your own handlers to it.

---

# Part 7: Promises

## 7.1 What is a Promise?

A **Promise** is a JavaScript object that represents the **eventual result (success or failure) of an asynchronous operation**. It is like a receipt: you get something now that stands for a value you will get later.

Analogy: you order a pizza and get a token. The token is not the pizza, but it is a promise that you will either get the pizza (success) or be told it could not be made (failure).

## 7.2 Creating a new Promise

You create a promise with the `Promise` constructor, passing it a function called the **executor**. The executor receives two functions: `resolve` (call on success) and `reject` (call on failure).

```js
const myPromise = new Promise((resolve, reject) => {
  const success = true;

  setTimeout(() => {
    if (success) {
      resolve("Pizza is ready!");
    } else {
      reject(new Error("Oven broke down"));
    }
  }, 2000);
});
```

The executor runs **immediately** when the promise is created.

## 7.3 The three states of a Promise

| State         | Meaning                                      | How it gets there                                                 |
| ------------- | -------------------------------------------- | ----------------------------------------------------------------- |
| **pending**   | Initial state; the work is still in progress | Promise was just created                                          |
| **fulfilled** | The operation succeeded and there is a value | `resolve(value)` was called                                       |
| **rejected**  | The operation failed and there is a reason   | `reject(error)` was called or an error was thrown in the executor |

Important rules:

- A promise starts as **pending**.
- It moves to **fulfilled** or **rejected** exactly once. This is called being **settled**.
- Once settled, it can **never change again**. Extra calls to `resolve` or `reject` are ignored. (This is what solves the "called twice" problem.)

## 7.4 Consuming an existing promise

Creating promises is less common than **using** them. Most APIs (like `fetch`) already return promises. You consume one by attaching handlers:

- `.then(onFulfilled)` runs when the promise is fulfilled.
- `.catch(onRejected)` runs when it is rejected.
- `.finally(onFinally)` runs either way.

```js
myPromise
  .then((message) => console.log(message)) // 'Pizza is ready!'
  .catch((error) => console.log(error.message));
```

Promise handlers are placed in the **microtask queue**, so they run after the current synchronous code finishes.

---

# Part 8: Promise Chaining

## 8.1 Chaining with .then

Every `.then()` **returns a new promise**. That is what makes chaining possible. Whatever you `return` inside a `.then` becomes the input of the next `.then`.

```js
Promise.resolve(2)
  .then((n) => n * 2) // 4
  .then((n) => n + 1) // 5
  .then((n) => console.log(n)); // 5
```

If you return **another promise**, the chain waits for it to settle before continuing. Now the callback hell example becomes flat:

```js
getUser(1)
  .then((user) => getOrders(user.id))
  .then((orders) => getOrderDetails(orders[0]))
  .then((details) => getShipping(details.id))
  .then((status) => console.log(status))
  .catch((error) => console.log("Something failed:", error));
```

> **Common beginner mistake:** forgetting to `return` inside `.then`. Without `return`, the next step receives `undefined` and does not wait for your async work.

## 8.2 Handling errors with .catch

`.catch(fn)` handles a rejection from **any earlier step in the chain**. It is shorthand for `.then(undefined, fn)`.

```js
fetchData()
  .then((data) => process(data))
  .catch((err) => console.log("Error:", err.message));
```

After `.catch` handles an error and returns normally, the chain **recovers** and continues in the fulfilled state:

```js
Promise.reject(new Error("Oops"))
  .catch((err) => "fallback value")
  .then((value) => console.log(value)); // 'fallback value'
```

## 8.3 The finally block

`.finally(fn)` runs **whether the promise was fulfilled or rejected**. It receives no arguments, and it passes the original result or error along. Use it for cleanup, such as hiding a loading spinner.

```js
showSpinner();

fetchData()
  .then((data) => render(data))
  .catch((err) => showError(err))
  .finally(() => hideSpinner());
```

## 8.4 An error thrown inside .then when there IS a .catch

If you `throw` inside a `.then`, the promise returned by that `.then` becomes **rejected**. The chain **skips** all following `.then` handlers and jumps to the nearest `.catch`.

```js
Promise.resolve("start")
  .then((v) => {
    throw new Error("Boom");
  })
  .then((v) => console.log("This is skipped"))
  .catch((err) => console.log("Caught:", err.message)); // Caught: Boom
```

## 8.5 An error thrown inside .then when there is NO .catch

The rejected promise has nobody to handle it. This is called an **unhandled promise rejection**.

```js
Promise.resolve("start").then((v) => {
  throw new Error("Boom");
});
// No .catch anywhere
```

What happens:

- **In the browser:** an error appears in the console ("Uncaught (in promise) Error: Boom"). The page keeps running, but your logic silently stopped and your user sees nothing.
- **In Node.js (v15 and later):** an unhandled rejection **crashes the process** by default.

The lesson: a thrown error does not disappear. It travels down the chain looking for a handler, and if it finds none, you get a failure that is hard to debug.

## 8.6 Why .catch must be placed at the end of the chain

A `.catch` only handles errors from the steps **above it**, not below it.

```js
// Bad: .catch in the middle
stepOne()
  .then(stepTwo)
  .catch(handleError) // only covers stepOne and stepTwo
  .then(stepThree) // errors here are NOT caught
  .then(stepFour); // errors here are NOT caught

// Good: .catch at the end
stepOne().then(stepTwo).then(stepThree).then(stepFour).catch(handleError); // covers every step above
```

Placing `.catch` at the end gives one safety net for the whole chain. (Placing a `.catch` in the middle is sometimes intentional, for example to provide a fallback value and continue, but then you should still add a final `.catch` at the end.)

## 8.7 Consuming multiple promises by chaining

When one task needs the result of another, chain them so they run **one after another (sequentially)**.

```js
getUser(1)
  .then((user) => getOrders(user.id)) // needs user
  .then((orders) => console.log(orders));
```

If tasks do not depend on each other, chaining wastes time because the second does not start until the first finishes. For independent tasks, use `Promise.all`.

## 8.8 Consuming multiple promises with Promise.all

`Promise.all([p1, p2, p3])` starts **all promises at the same time (in parallel)** and returns a new promise that:

- **fulfills** with an **array of results** (in the same order as the input) when **all** succeed.
- **rejects immediately** with the first error if **any one** fails.

```js
const p1 = fetch("/api/users").then((r) => r.json());
const p2 = fetch("/api/products").then((r) => r.json());
const p3 = fetch("/api/orders").then((r) => r.json());

Promise.all([p1, p2, p3])
  .then(([users, products, orders]) => {
    console.log(users, products, orders);
  })
  .catch((err) => console.log("One request failed:", err));
```

If each call takes 1 second, chaining takes about 3 seconds, while `Promise.all` takes about 1 second.

## 8.9 Error handling when using promises

Good practices:

1. **Always end a chain with `.catch`.** Never leave a promise chain without a handler.
2. **Throw real `Error` objects** (`new Error('message')`) so you get a stack trace, not plain strings.
3. **Decide what to do in `.catch`:** show a message, log it, retry, or return a fallback value. If you cannot handle the error, re-throw it so callers can see it.
4. **Use `.finally`** for cleanup that must always happen.
5. **Remember the `fetch` quirk:** `fetch` only rejects on network failure. An HTTP 404 or 500 still counts as fulfilled, so check `response.ok` yourself.

```js
fetch("/api/data")
  .then((response) => {
    if (!response.ok) {
      throw new Error("HTTP error " + response.status);
    }
    return response.json();
  })
  .then((data) => console.log(data))
  .catch((err) => console.log("Failed:", err.message))
  .finally(() => console.log("Done"));
```

## 8.10 Why error handling is the most important part of using a promise

- **Failure is normal in async work.** Networks drop, servers are down, files are missing, users enter bad data.
- **Silent failures are the worst bugs.** An unhandled rejection leaves your app stuck (a spinner that never stops, a button that does nothing) with no clue why.
- **Errors skip steps.** One failure early in a chain cancels every step after it, so you must decide what the user should see.
- **Production risk.** In Node.js an unhandled rejection can crash your whole server.
- **User experience.** Good error handling turns "nothing happens" into "We couldn’t load your data. Please try again."

The happy path is easy. Professional code is judged by how it behaves when things go wrong.

## 8.11 Promisifying callback-based functions

**Promisifying** means wrapping an old callback-style function so it returns a promise instead. The pattern: create a `new Promise`, call the original function inside, and call `resolve` or `reject` from its callback.

**Example 1: setTimeout**

```js
function delay(ms) {
  return new Promise((resolve) => {
    setTimeout(resolve, ms);
  });
}

delay(2000).then(() => console.log("2 seconds passed"));
```

**Example 2: fs.readFile (Node.js)**

Node’s callback convention is **error-first**: `callback(error, data)`.

```js
const fs = require("fs");

function readFilePromise(path) {
  return new Promise((resolve, reject) => {
    fs.readFile(path, "utf8", (err, data) => {
      if (err) {
        reject(err);
      } else {
        resolve(data);
      }
    });
  });
}

readFilePromise("notes.txt")
  .then((text) => console.log(text))
  .catch((err) => console.log("Could not read file:", err.message));
```

Node also provides `util.promisify(fs.readFile)` and `fs.promises.readFile` to do this for you.

---

# Part 9: Promise Helper Functions

These are **static methods** you call directly on `Promise`.

## 9.1 Promise.resolve(value)

Returns a promise that is **already fulfilled** with the given value. Useful for starting a chain or for converting a plain value into a promise.

```js
Promise.resolve(42).then((v) => console.log(v)); // 42
```

## 9.2 Promise.reject(reason)

Returns a promise that is **already rejected**.

```js
Promise.reject(new Error("No way")).catch((err) => console.log(err.message)); // No way
```

## 9.3 Promise.all(iterable)

Waits for **all** to fulfill. Rejects as soon as **one** rejects. Result is an array in input order.

```js
Promise.all([Promise.resolve(1), Promise.resolve(2), 3]).then((values) =>
  console.log(values),
); // [1, 2, 3]

Promise.all([Promise.resolve(1), Promise.reject(new Error("fail"))]).catch(
  (err) => console.log(err.message),
); // fail
```

**Use when:** you need every result, and one failure means the whole thing fails (for example, loading all data a page needs).

## 9.4 Promise.allSettled(iterable)

Waits for **all** to settle, whether fulfilled or rejected. It **never rejects**. Each result is an object: `{ status: 'fulfilled', value }` or `{ status: 'rejected', reason }`.

```js
Promise.allSettled([
  Promise.resolve("ok"),
  Promise.reject(new Error("bad")),
]).then((results) => console.log(results));
// [
//   { status: 'fulfilled', value: 'ok' },
//   { status: 'rejected', reason: Error: bad }
// ]
```

**Use when:** you want the outcome of every task and failures should not stop the others (for example, sending 10 emails and reporting which failed).

## 9.5 Promise.any(iterable)

Fulfills with the value of the **first promise to fulfill**. It ignores rejections unless **all** reject, in which case it rejects with an `AggregateError`.

```js
Promise.any([
  Promise.reject(new Error("server 1 down")),
  delay(500).then(() => "server 2 answered"),
  delay(900).then(() => "server 3 answered"),
]).then((v) => console.log(v)); // server 2 answered
```

**Use when:** you want the first **successful** result (for example, trying several mirror servers).

## 9.6 Promise.race(iterable)

Settles as soon as the **first promise settles**, whether it fulfills **or rejects**. The first one to finish decides the outcome.

```js
const timeout = new Promise((_, reject) =>
  setTimeout(() => reject(new Error("Timed out")), 3000),
);

Promise.race([fetch("/api/slow"), timeout])
  .then((r) => console.log("Got response"))
  .catch((err) => console.log(err.message));
```

**Use when:** you need the fastest result or a timeout pattern.

## 9.7 Comparison table

| Method               | Waits for       | Fulfills when              | Rejects when              | Result                  |
| -------------------- | --------------- | -------------------------- | ------------------------- | ----------------------- |
| `Promise.resolve`    | Nothing         | Immediately                | Never                     | The given value         |
| `Promise.reject`     | Nothing         | Never                      | Immediately               | The given reason        |
| `Promise.all`        | All             | All fulfill                | **Any one** rejects       | Array of values         |
| `Promise.allSettled` | All             | All settle                 | Never                     | Array of status objects |
| `Promise.any`        | First success   | **First one** fulfills     | **All** reject            | First value             |
| `Promise.race`       | First to settle | First settles as fulfilled | First settles as rejected | First outcome           |

---

# Part 10: Summary and Next Steps

**Key takeaways**

1. JavaScript runs one thing at a time using the **call stack**.
2. **Async code** lets slow tasks run in the background so the page does not freeze. The **browser** (Web APIs) does the waiting.
3. The **event loop** moves finished callbacks onto the stack when it is empty, with **microtasks (Promises) before regular tasks (timers)**.
4. **Callbacks** lead to **callback hell** and **inversion of control**.
5. A **Promise** is an object representing a future result, in one of three states (**pending, fulfilled, rejected**), settled only once.
6. **Chaining** with `.then` flattens nested code; always **return** values, and put **`.catch` at the end**.
7. **Error handling** is not optional: unhandled rejections cause silent failures or crashes.
8. Use `Promise.all`, `allSettled`, `any` and `race` to coordinate multiple promises.

**What to learn next:** `async/await`, which is syntax built on top of Promises that lets you write asynchronous code that looks synchronous, with `try/catch` for errors.

```js
async function showShipping() {
  try {
    const user = await getUser(1);
    const orders = await getOrders(user.id);
    console.log(orders);
  } catch (err) {
    console.log("Failed:", err.message);
  }
}
```

## Practice exercises

1. Predict the output order of a script that mixes `console.log`, `setTimeout(..., 0)` and `Promise.resolve().then(...)`, then run it to check.
2. Promisify `setInterval` into a function that resolves after N ticks.
3. Rewrite a nested callback example as a promise chain with a single `.catch`.
4. Fetch three public API endpoints with `Promise.all`, then repeat with `Promise.allSettled` after making one URL invalid, and compare the behavior.
5. Build a `fetchWithTimeout(url, ms)` function using `Promise.race`.
