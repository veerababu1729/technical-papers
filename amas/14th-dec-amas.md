# AMA Answers 14-12-2026.

## 1. What is the difference between `focus` and `blur` events in the DOM?
- `focus` fires when an element gains focus; `blur` fires when it loses focus.
- Neither bubbles. Use `focusin` / `focusout` for delegation.
- Typical use: `focus` to show hints, `blur` to validate input.

## 2. What is `JSON.parse()` in JavaScript?
Converts a JSON string into a JavaScript value. Throws `SyntaxError` on invalid JSON.
```js
JSON.parse('{"name":"Amar"}').name; // "Amar"
```

## 3. What is the difference between callbacks and Promises?
- **Callback:** a function passed to run on completion. Nesting leads to callback hell and error handling is manual.
- **Promise:** an object for a future result (pending, fulfilled, rejected). Supports chaining (`.then`), central `.catch`, and `async/await`.

## 4. What is the difference between TCP and UDP?
- **TCP:** connection-oriented, reliable, ordered, slower (HTTP, FTP, SSH).
- **UDP:** connectionless, no delivery guarantee, faster (DNS, streaming, gaming).

## 5. What are some commonly used array utility methods, and which are mutable and immutable?
- **Mutable:** `push`, `pop`, `shift`, `unshift`, `splice`, `sort`, `reverse`, `fill`
- **Immutable:** `map`, `filter`, `slice`, `concat`, `reduce`, `find`, `includes`, `flat`, `toSorted`, `toReversed`, `toSpliced`, `with`

## 6. What is the `filter()` method in JavaScript?
Returns a new array with elements for which the callback returns truthy. Original is unchanged.
```js
[1, 2, 3, 4].filter(n => n % 2 === 0); // [2, 4]
```

## 7. What is the difference between `Object.entries()` and `Object.fromEntries()`?
- `Object.entries(obj)`: object to array of `[key, value]` pairs.
- `Object.fromEntries(pairs)`: array of pairs to object.
```js
Object.entries({a: 1}); // [["a", 1]]
Object.fromEntries([["a", 1]]); // {a: 1}
```

## 8. What are the different ways to make JavaScript code asynchronous?
Callbacks, Promises, `async/await`, timers (`setTimeout`, `setInterval`), event listeners, `queueMicrotask`, Web APIs (`fetch`), Web Workers, async generators (`for await...of`).

## 9. What is the `Promise.all()` method, and how does it work?
Takes an array of promises and runs them concurrently.
- Resolves with an array of results (in input order) when all succeed.
- Rejects immediately when any one rejects.
```js
const [a, b] = await Promise.all([fetchA(), fetchB()]);
```

## 10. What is the difference between an application server and a web server?
- **Web server:** serves static content over HTTP (Nginx, Apache).
- **Application server:** runs business logic and generates dynamic content (Tomcat, JBoss).
- Often used together: web server as reverse proxy in front of an app server.

## 11. What is the `classList.toggle()` method in JavaScript?
Adds a class if absent, removes it if present. Returns `true` if the class is now present. Optional second argument `force`.
```js
el.classList.toggle("open");
```

## 12. What is the output of `typeof NaN` in JavaScript, and why?
Output: `"number"`. `NaN` is a special numeric value defined by IEEE 754, so it belongs to the `Number` type. Note `NaN !== NaN`; use `Number.isNaN()` to check.

## 13. Why does the microtask queue get priority?
After each task, the event loop fully drains the microtask queue before the next macrotask or render. This keeps Promise callbacks running right after the current code, so state stays consistent and updates apply before repaint.
```js
setTimeout(() => console.log("macro"), 0);
Promise.resolve().then(() => console.log("micro"));
// micro, macro
```

## 14. What is the `this` keyword in JavaScript?
Refers to the object executing the current code; its value depends on how the function is called.
- Method call `obj.fn()`: `obj`
- Plain function: `globalThis` (`undefined` in strict mode)
- `new Fn()`: the new object
- `call` / `apply` / `bind`: the specified object
- Arrow function: inherited from the enclosing scope

## 15. What is DNS?
Domain Name System: translates domain names (`example.com`) into IP addresses. Lookup flow: cache, recursive resolver, root server, TLD server, authoritative server. Common records: A, AAAA, CNAME, MX, TXT, NS.
