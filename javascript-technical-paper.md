# JavaScript Fundamentals: Revision Paper

## Table of Contents
1. [Datatypes](#1-datatypes)
2. [Scopes](#2-scopes)
3. [let, var, const](#3-let-var-const)
4. [Why not use var](#4-why-not-use-var)
5. [Why global variables are bad](#5-why-global-variables-are-bad)
6. [Truthy and falsy](#6-truthy-and-falsy)
7. [Function hoisting](#7-function-hoisting)
8. [Function without return](#8-function-without-return)
9. [Ways of declaring a function](#9-ways-of-declaring-a-function)
10. [Pass by value vs reference](#10-pass-by-value-vs-reference)
11. [Loops](#11-loops)
12. [Searching MDN](#12-searching-mdn)
13. [Array utility methods](#13-array-utility-methods)
14. [String utility methods](#14-string-utility-methods)
15. [Object utility methods](#15-object-utility-methods)
16. [forEach vs map/filter/reduce](#16-foreach-vs-mapfilterreduce)
17. [Mutable vs immutable methods](#17-mutable-vs-immutable-methods)
18. [try/catch](#18-trycatch)
19. [Throwing errors](#19-throwing-errors)
20. [throw new Error vs throw string](#20-throw-new-error-vs-throw-string)
21. [Reading stack traces](#21-reading-stack-traces)
22. [Importance of catch](#22-importance-of-catch)
23. [Spread operator](#23-spread-operator)
24. [Template literals](#24-template-literals)
25. [Default parameters](#25-default-parameters)
26. [Destructuring](#26-destructuring)
27. [Closures](#27-closures)
28. [Arrow vs regular functions](#28-arrow-vs-regular-functions)
29. [=== vs ==](#29--vs-)
30. [`=== undefined` vs `!value`](#30--undefined-vs-value)
31. [Array method chaining](#31-array-method-chaining)
32. [null vs undefined](#32-null-vs-undefined)
33. [Modules: require / module.exports / import / export](#33-modules)
34. [console methods](#34-console-methods)
35. [Best practices](#35-best-practices)
36. [Passing functions to functions](#36-passing-functions-to-functions)
37. [Named vs anonymous functions](#37-named-vs-anonymous-functions)
38. [Variable number of arguments](#38-variable-number-of-arguments)
39. [Debugging strategies](#39-debugging-strategies)

---

## 1. Datatypes
`[datatypes.md]`

**Primitives** (immutable, copied by value): `string`, `number`, `bigint`, `boolean`, `undefined`, `null`, `symbol`.
**Non-primitive**: `object` (arrays, functions, dates, etc.).

```js
const name = "Asha";            // string
const age = 29;                 // number
const big = 9007199254740993n;  // bigint
const isAdmin = false;          // boolean
let notSet;                     // undefined
const empty = null;             // null
const id = Symbol("id");        // symbol

const user = { name: "Asha" };  // object
const list = [1, 2, 3];         // object (array)
const fn = () => {};            // object (function)
```

```js
console.log(typeof name);   // "string"
console.log(typeof null);   // "object"  <- historical bug
console.log(typeof [] );    // "object"
console.log(Array.isArray([])); // true
console.log(typeof fn);     // "function"
console.log(typeof NaN);    // "number"
```

---

## 2. Scopes
`[scopes.md]`

Scope = where a variable is accessible.

```js
const g = "global";           // global scope

function demo() {
  const f = "function";       // function scope
  if (true) {
    const b = "block";        // block scope (let/const)
    var v = "var-leaks";      // var ignores block scope
    console.log(g, f, b);     // all visible
  }
  console.log(v);             // "var-leaks"
  console.log(b);             // ReferenceError
}
demo();
console.log(f);               // ReferenceError
```

**Lexical (nested) scope**: inner can read outer, never the reverse.

```js
function outer() {
  const a = 1;
  function inner() {
    const b = 2;
    console.log(a + b);       // 3
  }
  inner();
  // console.log(b);          // ReferenceError
}
outer();
```

---

## 3. let, var, const
`[let-var-const.md]`

| | `var` | `let` | `const` |
|---|---|---|---|
| Scope | function | block | block |
| Re-declare | yes | no | no |
| Re-assign | yes | yes | no |
| Hoisted | yes (`undefined`) | yes (TDZ) | yes (TDZ) |

```js
var a = 1; var a = 2;      // allowed
let b = 1; b = 2;          // allowed
// let b = 3;              // SyntaxError
const c = 1;
// c = 2;                  // TypeError
```

`const` blocks re-assignment, not mutation:

```js
const cart = [];
cart.push("pen");          // OK
// cart = [];              // TypeError
```

**Rule:** default to `const`, use `let` when reassigning, never `var`.

---

## 4. Why not use var
`[why-not-var.md]`

```js
// 1. Leaks out of blocks
for (var i = 0; i < 3; i++) {}
console.log(i);            // 3

// 2. Silent re-declaration
var total = 10;
var total = 99;            // overwrites, no error

// 3. Hoisted as undefined, hides bugs
console.log(price);        // undefined (no error!)
var price = 50;

// 4. Classic loop-closure bug
for (var j = 0; j < 3; j++) {
  setTimeout(() => console.log(j), 0);   // 3 3 3
}
for (let k = 0; k < 3; k++) {
  setTimeout(() => console.log(k), 0);   // 0 1 2
}
```

---

## 5. Why global variables are bad
`[global-variables.md]`

```js
let count = 0;                       // global

function addItem() { count++; }
function reset()   { count = 0; }    // anyone can change it

addItem(); reset();
```

Problems:
- **Name collisions** between files/libraries.
- **Hidden dependencies**: functions rely on state you can't see in their signature.
- **Hard to test and debug**: any code can modify it.
- **Memory**: lives for the whole program.

Better: pass data in, return data out.

```js
function addItem(count) {
  return count + 1;
}
let count = 0;
count = addItem(count);
```

---

## 6. Truthy and falsy
`[truthy-falsy.md]`

**Falsy (8 values):** `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`. Everything else is truthy.

```js
const values = [0, "", null, undefined, NaN, [], {}, "0", "false", -1];
for (const v of values) {
  console.log(JSON.stringify(v), "=>", Boolean(v));
}
// 0 false | "" false | null false | undefined false | NaN false
// [] true | {} true | "0" true | "false" true | -1 true
```

Gotcha:

```js
const qty = 0;
if (qty) { console.log("has items"); }  // skipped: 0 is valid but falsy
if (qty !== undefined) { /* safer */ }
```

---

## 7. Function hoisting
`[hoisting.md]`

| Declaration | Hoisted? | Access before declaration |
|---|---|---|
| function declaration | yes, whole function | works |
| `var` | yes, as `undefined` | `undefined` |
| `let` / `const` / `class` | yes, uninitialized (TDZ) | `ReferenceError` |
| function expression / arrow in `var` | variable only | `TypeError` |
| function expression / arrow in `let/const` | TDZ | `ReferenceError` |

```js
greet();                          // "hi" (works)
function greet() { console.log("hi"); }

// sayBye();                      // TypeError: sayBye is not a function
var sayBye = function () { console.log("bye"); };

// wave();                        // ReferenceError
const wave = () => console.log("wave");
```

---

## 8. Function without return
`[no-return.md]`

It returns `undefined`.

```js
function log(msg) {
  console.log(msg);
}
const result = log("hello");
console.log(result);              // undefined
```

```js
function check(n) {
  if (n > 0) return "positive";
  // no return for other paths
}
console.log(check(-1));           // undefined
```

Pitfall: a line break after `return`.

```js
function bad() {
  return
  { ok: true };
}
console.log(bad());               // undefined
```

---

## 9. Ways of declaring a function
`[function-declarations.md]`

```js
// 1. Declaration (hoisted)
function add(a, b) { return a + b; }

// 2. Expression (anonymous)
const sub = function (a, b) { return a - b; };

// 3. Named expression
const mul = function multiply(a, b) { return a * b; };

// 4. Arrow
const div = (a, b) => a / b;

// 5. Object method
const calc = {
  square(n) { return n * n; },
};

// 6. IIFE (runs immediately)
(function () { console.log("ran once"); })();
```

---

## 10. Pass by value vs reference
`[pass-by-value-reference.md]`

**Primitives are copied. Objects/arrays share a reference.**

```js
// Primitive
let a = 10;
let b = a;
b = 20;
console.log(a, b);                // 10 20

function bump(n) { n++; return n; }
let x = 5;
bump(x);
console.log(x);                   // 5 (unchanged)
```

```js
// Reference
const p1 = { city: "Pune" };
const p2 = p1;
p2.city = "Delhi";
console.log(p1.city);             // "Delhi"

function rename(o) { o.city = "Goa"; }
rename(p1);
console.log(p1.city);             // "Goa" (mutated)

function reassign(o) { o = { city: "X" }; }
reassign(p1);
console.log(p1.city);             // "Goa" (reassigning param does nothing outside)
```

Copying:

```js
const orig = { a: 1, nested: { b: 2 } };
const shallow = { ...orig };
const deep = structuredClone(orig);

shallow.nested.b = 99;
console.log(orig.nested.b);       // 99 (shallow shares nested)
deep.nested.b = 5;
console.log(orig.nested.b);       // 99 (deep is independent)
```

---

## 11. Loops
`[loops.md]`

```js
const fruits = ["apple", "mango", "kiwi"];
const car = { make: "Audi", year: 2020 };
```

```js
// for with numbers
for (let i = 0; i < fruits.length; i++) {
  console.log(i, fruits[i]);
}

// for...in : keys (use for objects, avoid for arrays)
for (const key in car) {
  console.log(key, car[key]);
}

// for...of : values of iterables (arrays, strings, Map, Set)
for (const fruit of fruits) {
  console.log(fruit);
}
for (const [i, fruit] of fruits.entries()) {
  console.log(i, fruit);
}

// forEach : array only, cannot break/return early
fruits.forEach((fruit, i) => console.log(i, fruit));

// while
let n = 3;
while (n > 0) {
  console.log(n--);
}

// do...while : runs at least once
let m = 0;
do { console.log(m++); } while (m < 1);
```

`break` and `continue` work in `for`, `for..in`, `for..of`, `while`, but **not** in `forEach`.

```js
for (const f of fruits) {
  if (f === "mango") break;
  console.log(f);                 // apple
}
```

---

## 12. Searching MDN
`[searching-mdn.md]`

1. Search: `mdn array splice` (or use the search bar on developer.mozilla.org).
2. Read, in order: **Syntax** → **Parameters** → **Return value** → **Examples**.
3. Check the **description** for: does it mutate? What does it return?
4. Check **Browser compatibility** at the bottom.

Quick questions to answer from any MDN page:
- What arguments does it take?
- What does it return?
- Does it change the original?
- What happens with an empty input?

Tip: add `mdn` before the topic (`mdn Object.entries`, `mdn Promise`), otherwise results are mixed with blog posts.

---

## 13. Array utility methods
`[array-methods.md]`

Test data used below:

```js
const nums = [10, 20, 30, 40];
```

### Basics

**`push(...items)`**: add to end. **Mutates**. Returns new length.
```js
const a = [1, 2];
const len = a.push(3);            // a = [1,2,3], len = 3
```

**`pop()`**: remove last. **Mutates**. Returns removed item.
```js
const b = [1, 2, 3];
const last = b.pop();             // last = 3, b = [1,2]
```

**`concat(...arrays)`**: merge. **Immutable**. Returns new array.
```js
const c = [1, 2].concat([3, 4]);  // [1,2,3,4]
```

**`slice(start, end)`**: copy portion (end excluded). **Immutable**.
```js
nums.slice(1, 3);                 // [20, 30]
nums.slice(-2);                   // [30, 40]
nums.slice();                     // shallow copy
```

**`splice(start, deleteCount, ...items)`**: remove/insert/replace. **Mutates**. Returns removed items.
```js
const d = [1, 2, 3, 4, 5];
d.splice(1, 2);                   // returns [2,3], d = [1,4,5]
d.splice(1, 0, "x", "y");         // insert, d = [1,"x","y",4,5]
d.splice(0, 1, "first");          // replace, d = ["first","x","y",4,5]
```

**`join(sep)`**: array → string. **Immutable**.
```js
["a", "b", "c"].join("-");        // "a-b-c"
```

**`flat(depth)`**: flatten nested arrays. **Immutable**.
```js
[1, [2, [3, [4]]]].flat();        // [1, 2, [3, [4]]]
[1, [2, [3, [4]]]].flat(2);       // [1, 2, 3, [4]]
[1, [2, [3, [4]]]].flat(Infinity);// [1, 2, 3, 4]
```

### Finding (all immutable)

```js
const users = [
  { id: 1, name: "Asha" },
  { id: 2, name: "Ravi" },
];

users.find(u => u.id === 2);          // { id: 2, name: "Ravi" } or undefined
users.findIndex(u => u.id === 2);     // 1  (or -1)

nums.indexOf(30);                     // 2  (or -1)
nums.includes(30);                    // true
nums.includes(99);                    // false

// indexOf / includes compare with ===, so objects need find
users.includes({ id: 1, name: "Asha" }); // false (different reference)
```

### Higher-order functions

**`forEach(fn)`**: run for each item. **Immutable** (unless you mutate inside). Returns `undefined`.
```js
nums.forEach((n, i) => console.log(i, n));
```

**`filter(fn)`**: keep items where fn is truthy. **Immutable**.
```js
nums.filter(n => n > 20);             // [30, 40]
```

**`map(fn)`**: transform each item, same length. **Immutable**.
```js
nums.map(n => n / 10);                // [1, 2, 3, 4]
users.map(u => u.name);               // ["Asha", "Ravi"]
```

**`reduce(fn, initial)`**: fold into a single value. **Immutable**.
```js
nums.reduce((sum, n) => sum + n, 0);  // 100

// tricky: build an object
const words = ["a", "b", "a", "c", "a"];
words.reduce((acc, w) => {
  acc[w] = (acc[w] || 0) + 1;
  return acc;
}, {});                               // { a: 3, b: 1, c: 1 }

// tricky: always pass an initial value (empty array without one throws)
[].reduce((a, b) => a + b);           // TypeError
[].reduce((a, b) => a + b, 0);        // 0
```

**`sort(compareFn)`**: **Mutates**. Default sort is by string.
```js
[10, 9, 1, 100].sort();               // [1, 10, 100, 9]  <- string order!
[10, 9, 1, 100].sort((a, b) => a - b);// [1, 9, 10, 100]
[10, 9, 1, 100].sort((a, b) => b - a);// [100, 10, 9, 1]

const people = [{ n: "Zed", age: 30 }, { n: "Amy", age: 25 }];
people.sort((a, b) => a.age - b.age); // by number
people.sort((a, b) => a.n.localeCompare(b.n)); // by string

// non-mutating alternatives
const sorted = [...nums].sort((a, b) => b - a);
const sorted2 = nums.toSorted((a, b) => b - a);   // ES2023
```

### Advanced: chaining
See [section 31](#31-array-method-chaining).

### Mutability cheat sheet

| Mutates original | Does not mutate |
|---|---|
| `push`, `pop`, `shift`, `unshift`, `splice`, `sort`, `reverse`, `fill` | `concat`, `slice`, `join`, `flat`, `find`, `findIndex`, `indexOf`, `includes`, `forEach`, `filter`, `map`, `reduce`, `toSorted`, `toReversed` |

---

## 14. String utility methods
`[string-methods.md]`

**All string methods are immutable.** Strings can't be changed; methods return new strings.

```js
const s = "  Hello, World  ";

s.length;                          // 16 (property)
s.trim();                          // "Hello, World"
s.trim().toUpperCase();            // "HELLO, WORLD"
s.trim().toLowerCase();            // "hello, world"

const t = "javascript";
t.charAt(0);                       // "j"
t.at(-1);                          // "t"
t[1];                              // "a"
t.slice(0, 4);                     // "java"
t.slice(-6);                       // "script"
t.substring(4);                    // "script"
t.indexOf("script");               // 4
t.includes("va");                  // true
t.startsWith("java");              // true
t.endsWith("pt");                  // true
t.replace("a", "A");               // "jAvascript" (first only)
t.replaceAll("a", "A");            // "jAvAscript"
t.repeat(2);                       // "javascriptjavascript"
"7".padStart(3, "0");              // "007"
"a,b,c".split(",");                // ["a","b","c"]
"hello".split("");                 // ["h","e","l","l","o"]
"ab".concat("cd");                 // "abcd"
```

Proof of immutability:

```js
let word = "cat";
word.toUpperCase();
console.log(word);                 // "cat" (unchanged)
word = word.toUpperCase();         // must reassign
console.log(word);                 // "CAT"
word[0] = "b";                     // silently ignored
```

Common combo, reverse a string:

```js
"hello".split("").reverse().join("");  // "olleh"
```

---

## 15. Object utility methods
`[object-methods.md]`

```js
const car = { id: 1, make: "Audi" };
```

| Method | Returns | Mutates? |
|---|---|---|
| `Object.keys(o)` | array of keys | no |
| `Object.values(o)` | array of values | no |
| `Object.entries(o)` | array of `[k, v]` | no |
| `Object.fromEntries(arr)` | new object | no |
| `Object.assign(target, ...src)` | target | **yes (target)** |
| `Object.hasOwn(o, k)` | boolean | no |
| `Object.freeze(o)` | same object | **yes** (locks it) |
| `Object.seal(o)` | same object | **yes** (locks shape) |
| `delete o.key` | boolean | **yes** |

```js
Object.keys(car);                  // ["id", "make"]
Object.values(car);                // [1, "Audi"]
Object.entries(car);               // [["id",1],["make","Audi"]]
Object.hasOwn(car, "id");          // true

// assign: safe merge uses an empty target
const merged = Object.assign({}, car, { year: 2020 });
// or spread
const merged2 = { ...car, year: 2020 };

// entries <-> fromEntries
const doubled = Object.fromEntries(
  Object.entries({ a: 1, b: 2 }).map(([k, v]) => [k, v * 2])
);                                 // { a: 2, b: 4 }
```

```js
// freeze: no add, update, delete (shallow)
const f = Object.freeze({ x: 1, inner: { y: 1 } });
f.x = 2;           // ignored
f.z = 3;           // ignored
delete f.x;        // ignored
f.inner.y = 99;    // works! freeze is shallow

// seal: no add/delete, update allowed
const s = Object.seal({ x: 1 });
s.x = 2;           // ok
s.z = 3;           // ignored
delete s.x;        // ignored
```

Add `"use strict";` at the top and the ignored operations throw `TypeError` instead.

Access / loop:

```js
car.make;           car["make"];
const key = "make"; car[key];
car.color;                         // undefined
car?.owner?.name;                  // undefined (optional chaining, no crash)

for (const [k, v] of Object.entries(car)) console.log(k, v);
```

---

## 16. forEach vs map/filter/reduce
`[foreach-vs-map-filter-reduce.md]`

| Need | Use |
|---|---|
| Just do something per item (log, save, DOM) | `forEach` |
| New array, same length, transformed | `map` |
| New array, fewer items | `filter` |
| One value (sum, object, string) | `reduce` |
| Find one item | `find` |
| Check any/all | `some` / `every` |

```js
const prices = [100, 250, 80];

// forEach: side effect, returns nothing
prices.forEach(p => console.log(p));

// map: transform
const withTax = prices.map(p => p * 1.18);

// filter: select
const expensive = prices.filter(p => p > 90);

// reduce: aggregate
const total = prices.reduce((sum, p) => sum + p, 0);
```

Anti-pattern: using `map` or `forEach` for the wrong job.

```js
// BAD: map used for side effects (result thrown away)
prices.map(p => console.log(p));

// BAD: forEach to build an array
const out = [];
prices.forEach(p => out.push(p * 2));
// GOOD
const out2 = prices.map(p => p * 2);
```

---

## 17. Mutable vs immutable methods
`[mutable-immutable.md]`

- **Mutable method**: changes the original array/object.
- **Immutable method**: leaves original untouched, returns a new value.

```js
const arr = [3, 1, 2];

arr.push(4);                       // mutates
arr.sort();                        // mutates
const copy = arr.slice();          // immutable
const mapped = arr.map(n => n * 2);// immutable

// Safe pattern: copy first, then mutate the copy
const sortedCopy = [...arr].sort((a, b) => a - b);
```

Why it matters:

```js
function addTax(items) {
  items.sort();                    // mutates caller's array (surprise!)
  return items.map(i => i * 1.1);
}
const original = [30, 10, 20];
addTax(original);
console.log(original);             // [10, 20, 30] changed
```

Immutable updates on objects/arrays:

```js
const state = { name: "A", tags: ["x"] };
const next = { ...state, name: "B", tags: [...state.tags, "y"] };
// state is unchanged

const removed = state.tags.filter(t => t !== "x");     // remove item
const replaced = state.tags.map(t => t === "x" ? "z" : t); // replace item
```

---

## 18. try/catch
`[try-catch.md]`

```js
try {
  const data = JSON.parse("{ bad json");
  console.log(data);
} catch (error) {
  console.error("Parse failed:", error.message);
} finally {
  console.log("always runs");      // cleanup
}
```

- `try`: code that may fail.
- `catch(error)`: runs only if something is thrown.
- `finally`: runs always (success or failure).
- Handles **runtime** errors, not syntax errors.
- Async: use `try/catch` with `await`.

```js
async function load() {
  try {
    const res = await fetch("https://example.com/api");
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return await res.json();
  } catch (err) {
    console.error("load failed:", err.message);
    return null;
  }
}
```

Error types: `Error`, `TypeError`, `ReferenceError`, `SyntaxError`, `RangeError`.

---

## 19. Throwing errors
`[throwing-errors.md]`

```js
function divide(a, b) {
  if (b === 0) {
    throw new Error("Cannot divide by zero");
  }
  return a / b;
}

try {
  divide(4, 0);
} catch (e) {
  console.log(e.message);          // "Cannot divide by zero"
}
```

Validate input early:

```js
function setAge(age) {
  if (typeof age !== "number") throw new TypeError("age must be a number");
  if (age < 0) throw new RangeError("age cannot be negative");
  return age;
}
```

Custom error:

```js
class ValidationError extends Error {
  constructor(message, field) {
    super(message);
    this.name = "ValidationError";
    this.field = field;
  }
}

try {
  throw new ValidationError("Email required", "email");
} catch (e) {
  if (e instanceof ValidationError) console.log(e.field);   // "email"
  else throw e;                    // rethrow unknown errors
}
```

---

## 20. throw new Error vs throw string
`[throw-error-vs-string.md]`

```js
try { throw new Error("boom"); }
catch (e) {
  console.log(e.message);          // "boom"
  console.log(e.name);             // "Error"
  console.log(e.stack);            // trace with file:line
  console.log(e instanceof Error); // true
}

try { throw "boom"; }
catch (e) {
  console.log(typeof e);           // "string"
  console.log(e.message);          // undefined
  console.log(e.stack);            // undefined  <- no trace!
}
```

| | `throw new Error("x")` | `throw "x"` |
|---|---|---|
| Stack trace | yes | no |
| `.message` / `.name` | yes | no |
| `instanceof Error` | yes | no |
| Works with tooling/loggers | yes | poorly |

**Always throw `Error` objects.**

---

## 21. Reading stack traces
`[stack-traces.md]`

Example program:

```js
// index.js
function getUserName(user) {
  return user.name.toUpperCase();
}
function main() {
  const user = { id: 1 };          // no name
  console.log(getUserName(user));
}
main();
```

Output:

```
/app/index.js:3
  return user.name.toUpperCase();
                   ^

TypeError: Cannot read properties of undefined (reading 'toUpperCase')
    at getUserName (/app/index.js:3:21)
    at main (/app/index.js:7:15)
    at Object.<anonymous> (/app/index.js:9:1)
```

How to read it:
1. **Error type + message** (first line): `TypeError`, what went wrong, `toUpperCase` on `undefined`, so `user.name` is `undefined`.
2. **Top frame** (`at getUserName (/app/index.js:3:21)`): where it blew up (file:line:column).
3. **Frames below**: who called whom, newest to oldest. Follow the chain to find where bad data came from.
4. Open the file at that line, inspect the variable one step before the crash.
5. Ignore frames inside `node_modules` / `node:internal` at first. Find the first frame in *your* code.

Common messages:

| Message | Meaning |
|---|---|
| `x is not defined` | `ReferenceError`, variable never declared / out of scope |
| `Cannot read properties of undefined (reading 'y')` | accessed `.y` on `undefined`/`null` |
| `x is not a function` | calling something that isn't a function |
| `Assignment to constant variable` | reassigning a `const` |
| `Unexpected token` | `SyntaxError`, bad syntax / bad JSON |
| `Maximum call stack size exceeded` | infinite recursion |

**Daily 2-week practice plan**
- Each day: break code on purpose (one error type), read the trace, write down: type, message, file:line, root cause, fix.
- Week 1: `ReferenceError`, `TypeError`, `SyntaxError`, JSON parse errors, `RangeError`.
- Week 2: errors across multiple files/functions, async errors, errors in callbacks, other people's code.
- Keep an `errors-log.md`: `date | error | cause | fix`.

---

## 22. Importance of catch
`[catch-block.md]`

```js
// No catch: crash, rest of the program dies
JSON.parse("{bad");
console.log("never reached");
```

```js
// With catch: graceful handling
try {
  JSON.parse("{bad");
} catch (e) {
  console.error("Invalid config, using defaults");
}
console.log("program continues");
```

Rules:
- Catch where you can **do something useful** (retry, default, message to user).
- Never leave it empty (swallowed errors are invisible bugs).
- Log the error or rethrow.

```js
// BAD
try { risky(); } catch (e) {}

// GOOD
try { risky(); }
catch (e) {
  console.error("risky failed:", e);
  throw e;                         // or handle
}
```

Async: an unhandled promise rejection can crash Node.

```js
fetchData().catch(err => console.error(err));
```

---

## 23. Spread operator
`[spread-operator.md]`

```js
// Copy / merge arrays
const a = [1, 2];
const b = [3, 4];
const copy = [...a];
const all = [...a, ...b, 5];       // [1,2,3,4,5]

// Copy / merge objects (later keys win)
const base = { x: 1, y: 2 };
const updated = { ...base, y: 99, z: 3 };  // { x:1, y:99, z:3 }

// Spread into function arguments
Math.max(...[4, 9, 2]);            // 9

// String to chars
[..."abc"];                        // ["a","b","c"]

// Remove duplicates
[...new Set([1, 1, 2, 3, 3])];     // [1,2,3]
```

Note: spread is a **shallow** copy.

```js
const o = { n: { v: 1 } };
const c = { ...o };
c.n.v = 2;
console.log(o.n.v);                // 2
```

Rest (same `...` syntax, collects instead of expands): see [section 38](#38-variable-number-of-arguments).

---

## 24. Template literals
`[template-literals.md]`

```js
const name = "Asha";
const items = 3;

// Interpolation
console.log(`Hi ${name}, you have ${items} items`);

// Expressions
console.log(`Total: ${items * 49.5}`);
console.log(`Status: ${items > 0 ? "active" : "empty"}`);

// Multi-line
const html = `
<ul>
  <li>${name}</li>
</ul>`;

// Instead of concatenation
const old = "Hi " + name + ", you have " + items + " items";
```

---

## 25. Default parameters
`[default-parameters.md]`

```js
function greet(name = "Guest", greeting = "Hello") {
  return `${greeting}, ${name}!`;
}

greet();                           // "Hello, Guest!"
greet("Asha");                     // "Hello, Asha!"
greet(undefined, "Hey");           // "Hey, Guest!"
greet(null);                       // "Hello, null!"  (null does NOT trigger default)
```

Defaults can use earlier params or call functions:

```js
function box(w, h = w) { return w * h; }
box(4);                            // 16
```

Pair with destructuring:

```js
function connect({ host = "localhost", port = 3000 } = {}) {
  return `${host}:${port}`;
}
connect();                         // "localhost:3000"
connect({ port: 8080 });           // "localhost:8080"
```

---

## 26. Destructuring
`[destructuring.md]`

```js
// Arrays: by position
const [first, second, ...rest] = [10, 20, 30, 40];
// first=10, second=20, rest=[30,40]
const [, , third] = [10, 20, 30];  // skip items

// Swap
let a = 1, b = 2;
[a, b] = [b, a];

// Objects: by name
const user = { id: 7, name: "Asha", address: { city: "Pune" } };
const { id, name } = user;
const { name: userName } = user;                 // rename
const { role = "member" } = user;                // default
const { address: { city } } = user;              // nested
const { id: uid, ...others } = user;             // rest

// In function parameters
function show({ name, id }) {
  return `${id}: ${name}`;
}
show(user);

// In loops
for (const [k, v] of Object.entries({ a: 1, b: 2 })) console.log(k, v);
const pairs = [{ n: "x", v: 1 }];
pairs.forEach(({ n, v }) => console.log(n, v));
```

---

## 27. Closures
`[closures.md]`

A closure is a function that **remembers the variables of the scope where it was created**, even after that scope has finished.

```js
function makeCounter() {
  let count = 0;                   // private
  return function () {
    count++;
    return count;
  };
}

const c1 = makeCounter();
const c2 = makeCounter();
c1(); c1();                        // 1, 2
c2();                              // 1 (separate closure)
// count is not accessible from outside
```

Private state with a public API:

```js
function createWallet(initial) {
  let balance = initial;
  return {
    deposit(n) { balance += n; },
    getBalance() { return balance; },
  };
}
const w = createWallet(100);
w.deposit(50);
w.getBalance();                    // 150
w.balance;                         // undefined
```

Pre-configured functions:

```js
const multiplyBy = factor => n => n * factor;
const triple = multiplyBy(3);
triple(5);                         // 15
```

---

## 28. Arrow vs regular functions
`[arrow-vs-regular.md]`

| | Regular | Arrow |
|---|---|---|
| Syntax | `function f() {}` | `() => {}` |
| Own `this` | yes (depends on caller) | no (inherits from outer scope) |
| `arguments` object | yes | no (use rest `...args`) |
| Can be constructor (`new`) | yes | no |
| Hoisted (declaration) | yes | no |
| Implicit return | no | yes (single expression) |

```js
const sq = n => n * n;             // implicit return
const mk = n => ({ value: n });    // return object: wrap in ()
```

`this` difference:

```js
const timer = {
  seconds: 0,
  startRegular() {
    setTimeout(function () {
      console.log(this.seconds);   // undefined (this is not timer)
    }, 0);
  },
  startArrow() {
    setTimeout(() => {
      console.log(this.seconds);   // 0 (inherits this from startArrow)
    }, 0);
  },
};
timer.startRegular();
timer.startArrow();
```

Don't use an arrow as an object method:

```js
const obj = {
  name: "x",
  bad: () => this.name,            // undefined
  good() { return this.name; },    // "x"
};
```

`arguments`:

```js
function reg() { return arguments.length; }
const arr = (...args) => args.length;
reg(1, 2, 3);                      // 3
arr(1, 2, 3);                      // 3
```

---

## 29. === vs ==
`[equality.md]`

- `==` loose: converts types before comparing.
- `===` strict: no conversion, type must match.

```js
5 == "5";            // true
5 === "5";           // false
0 == false;          // true
0 === false;         // false
"" == 0;             // true
null == undefined;   // true
null === undefined;  // false
NaN == NaN;          // false
NaN === NaN;         // false  (use Number.isNaN(x))
[] == false;         // true  (!)
```

Objects compare by reference:

```js
({ a: 1 }) === ({ a: 1 });         // false
const o = { a: 1 };
o === o;                           // true
```

**Always use `===` and `!==`.** The one accepted use of `==`: `x == null` checks for both `null` and `undefined`.

---

## 30. `=== undefined` vs `!value`
`[undefined-vs-falsy-check.md]`

`!value` is true for **all falsy values**, not only missing ones.

```js
function setQty(qty) {
  if (!qty) {
    qty = 1;                       // BUG: 0 and "" also replaced
  }
  return qty;
}
setQty(0);                         // 1  (wrong, 0 was valid)

function setQtyFixed(qty) {
  if (qty === undefined) qty = 1;
  return qty;
}
setQtyFixed(0);                    // 0  (correct)
```

```js
const config = { retries: 0, debug: false, name: "" };

if (!config.retries) { /* runs, but 0 is valid */ }
if (config.retries === undefined) { /* does not run, correct */ }
```

Use `!value` only when **any** falsy value should be treated as "empty". Otherwise be explicit (`=== undefined`, `=== null`, `??`).

```js
const retries = config.retries ?? 3;   // 0 (only null/undefined fall back)
const bad = config.retries || 3;       // 3 (wrong)
```

---

## 31. Array method chaining
`[array-chaining.md]`

Each method returns an array (or value), so the next method can be called on it.

```js
const orders = [
  { id: 1, item: "pen",    price: 10, qty: 5, paid: true  },
  { id: 2, item: "book",   price: 50, qty: 2, paid: false },
  { id: 3, item: "bag",    price: 80, qty: 1, paid: true  },
  { id: 4, item: "pencil", price: 5,  qty: 10, paid: true },
];

// total revenue of paid orders
const revenue = orders
  .filter(o => o.paid)
  .map(o => o.price * o.qty)
  .reduce((sum, n) => sum + n, 0);
console.log(revenue);              // 180

// names of top 2 most expensive items
const top2 = [...orders]
  .sort((a, b) => b.price - a.price)
  .slice(0, 2)
  .map(o => o.item);               // ["bag", "book"]

// unique words, sorted
"b a c a b"
  .split(" ")
  .filter((w, i, arr) => arr.indexOf(w) === i)
  .sort()
  .join(",");                      // "a,b,c"
```

Tips:
- One step per line for readability.
- `sort` mutates; copy first when chaining on source data.
- `forEach` returns `undefined`, so it ends a chain.

---

## 32. null vs undefined
`[null-vs-undefined.md]`

| | `undefined` | `null` |
|---|---|---|
| Meaning | value not assigned / missing | intentionally empty |
| Set by | JavaScript | developer |
| `typeof` | `"undefined"` | `"object"` (legacy quirk) |

```js
let a;                             // undefined
const o = { x: 1 };
o.y;                               // undefined (missing property)
function f(p) { return p; }
f();                               // undefined (missing argument)
[1, 2][5];                         // undefined (out of range)

let user = null;                   // "no user yet", set on purpose

null == undefined;                 // true
null === undefined;                // false
```

```js
const val = null;
val ?? "default";                  // "default"
val?.name;                         // undefined (no crash)
```

---

## 33. Modules
`[modules.md]`

### CommonJS (`require` / `module.exports`): default in Node

```js
// math.js
function add(a, b) { return a + b; }
function sub(a, b) { return a - b; }

module.exports = { add, sub };            // export many
// module.exports = add;                  // or export one thing
```

```js
// app.js
const { add, sub } = require("./math");   // destructure
const math = require("./math");           // or whole object
const fs = require("fs");                 // built-in module
console.log(add(2, 3), math.sub(5, 1));
```

Gotchas:
- Use a relative path (`./math`) for your own files.
- Assigning `module.exports = ...` replaces the whole export object.
- Modules are cached: code runs once, then the same exports are reused.

### ES Modules (`import` / `export`)

Enable with `"type": "module"` in `package.json` or `.mjs` files.

```js
// utils.js
export const PI = 3.14;                   // named
export function square(n) { return n * n; }
export default function greet(n) { return `Hi ${n}`; }   // default (one per file)
```

```js
// main.js
import greet, { PI, square } from "./utils.js";
import { square as sq } from "./utils.js";    // rename
import * as utils from "./utils.js";          // namespace
```

| | CommonJS | ES Modules |
|---|---|---|
| Export | `module.exports` | `export` / `export default` |
| Import | `require()` | `import` |
| Loading | synchronous, runtime | static, analysed at parse time |
| File extension in path | optional | required in Node |

---

## 34. console methods
`[console-methods.md]`

```js
console.log("normal output");
console.info("informational");
console.warn("warning");                   // stderr, yellow
console.error("error");                    // stderr, red
console.debug("debug detail");

console.table([{ a: 1, b: 2 }, { a: 3, b: 4 }]);   // table view
console.dir({ a: { b: { c: 1 } } }, { depth: null }); // full object
console.group("Group");
console.log("inside");
console.groupEnd();

console.time("loop");
for (let i = 0; i < 1e6; i++) {}
console.timeEnd("loop");                   // loop: 2.3ms

console.count("clicks");                   // clicks: 1
console.count("clicks");                   // clicks: 2

console.assert(1 === 2, "math is broken"); // prints only if false
console.trace("who called me?");           // prints stack trace

console.log("name: %s, age: %d", "Asha", 29);   // format specifiers
```

Use `error` for errors (separate stream, easy to filter), `warn` for non-fatal issues, `log`/`info` for normal flow.

---

## 35. Best practices
`[best-practices.md]`

```js
// 1. Indentation: 2 spaces, consistent
function ok() {
  if (true) {
    return 1;
  }
}

// 2. Naming: camelCase for variables/functions
const userName = "Asha";
function getUserName() {}

// 3. PascalCase for classes, UPPER_SNAKE for constants
class UserProfile {}
const MAX_RETRIES = 3;

// 4. Descriptive names; booleans start with is/has/can
const isLoggedIn = true;
const hasAccess = false;
// bad: const x = 1; const flag = true;

// 5. Arrays plural, items singular
const users = [];
for (const user of users) {}
// loop counters: i, j, k only for simple numeric loops
for (let i = 0; i < users.length; i++) {}

// 6. const by default, no var
// 7. Always ===
// 8. Semicolons used consistently
// 9. One function = one job, keep functions small
function calculateTotal(items) {
  return items.reduce((sum, i) => sum + i.price, 0);
}

// 10. No magic numbers
const TAX_RATE = 0.18;
const total = price * (1 + TAX_RATE);

// 11. Early return instead of deep nesting
function process(user) {
  if (!user) return null;
  if (!user.active) return null;
  return user.name;
}

// 12. Don't mutate arguments; return new values
// 13. Comments explain *why*, not *what*
// 14. Remove unused variables and dead code / console.logs
// 15. Handle errors, validate input
```

> Check the LMS list and add any item missing here.

---

## 36. Passing functions to functions
`[callbacks.md]`

Functions are values: store them, pass them, return them.

```js
function repeat(times, action) {
  for (let i = 0; i < times; i++) {
    action(i);                     // invoke on demand
  }
}

repeat(3, i => console.log("run", i));

function sayHi() { console.log("hi"); }
repeat(2, sayHi);                  // pass name only, no ()
// repeat(2, sayHi());             // wrong: passes the result (undefined)
```

Custom higher-order function:

```js
function applyIf(items, condition, action) {
  for (const item of items) {
    if (condition(item)) action(item);
  }
}
applyIf([1, 2, 3, 4], n => n % 2 === 0, n => console.log(n));  // 2, 4
```

Callback with error handling:

```js
function fetchUser(id, onSuccess, onError) {
  if (id <= 0) return onError(new Error("invalid id"));
  onSuccess({ id, name: "Asha" });
}
fetchUser(1, u => console.log(u), e => console.error(e.message));
```

---

## 37. Named vs anonymous functions
`[named-vs-anonymous.md]`

```js
// Named
function add(a, b) { return a + b; }
const mul = function multiply(a, b) { return a * b; };

// Anonymous
const sub = function (a, b) { return a - b; };
[1, 2, 3].map(function (n) { return n * 2; });
[1, 2, 3].map(n => n * 2);
setTimeout(() => console.log("done"), 100);
```

Why prefer named:
- **Stack traces** show the name, so debugging is easier.
- Can call itself (recursion).
- Self-documenting.

```js
const fact = function f(n) { return n <= 1 ? 1 : n * f(n - 1); };

[1].forEach(function () { throw new Error("x"); });
// trace: at <anonymous>
[1].forEach(function process() { throw new Error("x"); });
// trace: at process
```

Note: `const sub = function () {}` and `const sq = () => {}` get the variable's name automatically (`sub.name === "sub"`), but inline callbacks stay anonymous.

---

## 38. Variable number of arguments
`[variable-arguments.md]`

```js
// Rest parameters (preferred): real array
function sum(...numbers) {
  return numbers.reduce((t, n) => t + n, 0);
}
sum();                             // 0
sum(1, 2, 3, 4);                   // 10

// Rest must be last, with named params before it
function log(level, ...messages) {
  console.log(level, messages.join(" "));
}
log("INFO", "server", "started");

// Spread an array into arguments
const nums = [4, 9, 2];
sum(...nums);                      // 15

// Old way: arguments object (array-like, not in arrow functions)
function oldSum() {
  let total = 0;
  for (let i = 0; i < arguments.length; i++) total += arguments[i];
  return total;
}
```

---

## 39. Debugging strategies
`[debugging.md]`

1. **Reproduce** reliably. Find the smallest input that fails.
2. **Read the error** and stack trace first ([section 21](#21-reading-stack-traces)).
3. **Print and inspect**:
   ```js
   console.log("value:", value);
   console.table(rows);
   console.log(JSON.stringify(obj, null, 2));
   console.log(typeof value, Array.isArray(value));
   ```
4. **Use the debugger**:
   ```js
   function calc(items) {
     debugger;                     // pauses when DevTools is open
     return items.map(i => i.price * i.qty);
   }
   ```
   - Browser: DevTools → Sources → breakpoints, watch, call stack.
   - Node: `node --inspect-brk app.js`, then open `chrome://inspect`.
   - VS Code: click the gutter for a breakpoint, press F5.
5. **Divide and conquer**: comment out half the code, or log at the start/middle/end, to narrow where it goes wrong.
6. **Check assumptions**: is it the type you think? Is the array empty? Is it `undefined`? Is the function even called?
7. **Isolate** the failing logic into a tiny file and test it alone.
8. **Change one thing at a time**, and re-run.
9. **Rubber-duck**: explain the code line by line out loud.
10. **Search** the exact error message (without your file paths), check MDN and docs.
11. **Fix the root cause**, not the symptom; then remove debug logs.

Typical culprits checklist:
- Mutation of shared arrays/objects.
- `==` vs `===`, truthy/falsy checks on `0` or `""`.
- Forgotten `return` in a function or arrow with `{}`.
- `await` missing on async calls.
- Wrong scope, shadowed variable, off-by-one in loops.
