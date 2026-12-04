# 04-12-2026 AMA Answers:

## 1. Difference between `push()` and `unshift()`

Both add elements to an array and return the new length. `push()` adds to the **end**, and `unshift()` adds to the **beginning**.

```js
const arr = [2, 3];
arr.push(4);     // [2, 3, 4]
arr.unshift(1);  // [1, 2, 3, 4]
```

`unshift()` is slower on large arrays because every existing element has to be re-indexed.

## 2. What is strict mode?

Strict mode is a restricted variant of JavaScript, enabled with `"use strict";`. It catches common mistakes by throwing errors instead of failing silently.

```js
"use strict";
x = 10; // ReferenceError: x is not defined
```

- Undeclared variables are not allowed.
- Duplicate parameter names are not allowed.
- `this` is `undefined` in plain functions (not `window`).
- Deleting non-deletable properties throws an error.

ES modules and classes are strict by default.

## 3. Difference between `while` and `do-while`

| `while` | `do-while` |
|---|---|
| Checks the condition **before** each iteration | Checks the condition **after** each iteration |
| May run **zero** times | Runs **at least once** |

```js
let i = 10;
while (i < 5) { console.log("while"); }        // never runs
do { console.log("do-while"); } while (i < 5); // runs once
```

## 4. Why do we use modules?

Modules let you split code into separate files and share it with `export` and `import`.

- **Organization:** code is split into small, focused files.
- **Reusability:** the same code can be imported anywhere.
- **No global pollution:** each module has its own scope.
- **Maintainability:** dependencies are explicit.

```js
// math.js
export const add = (a, b) => a + b;

// app.js
import { add } from "./math.js";
```

## 5. Output when calling a function before declaring it

It depends on how the function is defined.

```js
sayHi();                         // works: "Hi" (function declarations are hoisted)
function sayHi() { console.log("Hi"); }

greet();                         // TypeError: greet is not a function
var greet = function () {};      // only the variable is hoisted, as undefined

hello();                         // ReferenceError (temporal dead zone)
const hello = () => {};
```

## 6. Use of `shift()`

`shift()` removes the **first** element of an array and returns it. It changes the original array and shifts the remaining elements down.

```js
const arr = [1, 2, 3];
const first = arr.shift(); // first = 1, arr = [2, 3]
```

On an empty array it returns `undefined`.

## 7. Output when logging a variable before declaring it

```js
console.log(a); // undefined (var is hoisted, but not its value)
var a = 5;

console.log(b); // ReferenceError: Cannot access 'b' before initialization
let b = 5;      // same for const (temporal dead zone)

console.log(c); // ReferenceError: c is not defined (never declared)
const c = 23;
```

## 8. Use of `find()`

`find()` returns the **first element** that satisfies a test function, or `undefined` if none does. It stops at the first match.

```js
const nums = [5, 12, 8, 130];
nums.find(n => n > 10);  // 12
nums.find(n => n > 500); // undefined
```

Use `findIndex()` if you need the index instead.

## 9. What is the spread operator?

The spread operator (`...`) expands an iterable (array, string, object) into individual elements.

```js
const a = [1, 2];
const b = [...a, 3, 4];         // [1, 2, 3, 4]  (copy/merge arrays)

const obj = { x: 1 };
const copy = { ...obj, y: 2 };  // { x: 1, y: 2 }

Math.max(...[3, 7, 5]);         // 7  (pass array as arguments)
```

The copy is shallow, so nested objects are still shared by reference.

## 10. Output if a function returns nothing

It returns `undefined`.

```js
function test() { const x = 5; }
console.log(test()); // undefined
```

## 11. What is an arrow function?

An arrow function is a shorter syntax for writing functions, introduced in ES6.

```js
const add = (a, b) => a + b;   // implicit return
const square = x => x * x;     // single parameter, no parentheses needed
```

- It has no `this` of its own and uses the surrounding (lexical) `this`.
- It has no `arguments` object.
- It cannot be used as a constructor with `new`.

## 12. Difference between `==` and `===`

| `==` (loose equality) | `===` (strict equality) |
|---|---|
| Converts types before comparing | Compares value **and** type |
| `5 == "5"` → `true` | `5 === "5"` → `false` |
| `0 == false` → `true` | `0 === false` → `false` |
| `null == undefined` → `true` | `null === undefined` → `false` |

`===` is generally recommended because it avoids unexpected type coercion.

## 13. What is npm?

npm (Node Package Manager) is the default package manager for Node.js. It has two parts:

- **A registry:** an online collection of open-source packages.
- **A CLI tool:** it installs, updates and manages dependencies, and runs scripts.

```bash
npm init -y          # create package.json
npm install lodash   # install a package
npm run start        # run a script
```

Dependencies are tracked in `package.json`.

## 14. What is the type of JSON?

- JSON (JavaScript Object Notation) is a **text-based data format**. When transmitted or stored, it is a **string** (MIME type `application/json`).
- Valid JSON values are: object, array, string, number, boolean and `null`.
- In JavaScript, `typeof JSON` is `"object"`, because `JSON` is a built-in object providing `JSON.parse()` and `JSON.stringify()`.

```js
const text = '{"name":"A"}';
typeof text;              // "string"
typeof JSON.parse(text);  // "object"
typeof JSON;              // "object"
```
