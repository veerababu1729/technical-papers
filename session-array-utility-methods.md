
<p align="center">
  <img src="image-2.png" alt="JavaScript Array Utility Methods" />
</p>
<img width="512" height="340" alt="image" src="https://github.com/user-attachments/assets/86063e18-3016-4afd-aef3-b7f40deec3bc" />


# JavaScript Array Utility Methods

### Session Notes | Palepu Veerababu

> **Goal:** Understand the most-used JavaScript array methods, what they do, how to use them, and—most importantly—whether they modify the original array.

---

## 1. First, understand mutability

An **array** stores an ordered collection of values.

```javascript
const fruits = ["apple", "banana", "mango"];
```

- **Mutable method:** changes the original array.
- **Immutable (non-mutating) method:** leaves the original array unchanged. It may return a new array, a value, or a boolean.

```javascript
const numbers = [10, 20, 30];

numbers.push(40);       // Mutable: changes numbers
console.log(numbers);   // [10, 20, 30, 40]

const result = numbers.slice(1, 3); // Non-mutating: creates a new array
console.log(result);    // [20, 30]
console.log(numbers);   // [10, 20, 30, 40]
```

> **Important:** "Immutable" here means *the method does not mutate the original array*. It does not mean JavaScript arrays themselves are immutable.

---

## 2. Methods at a glance

### Methods that mutate the original array

| Method        | Purpose                                      | What it returns       |
| ------------- | -------------------------------------------- | --------------------- |
| `push()`      | Add item(s) at the end                       | New length            |
| `pop()`       | Remove the last item                         | Removed item          |
| `unshift()`   | Add item(s) at the beginning                 | New length            |
| `shift()`     | Remove the first item                        | Removed item          |
| `splice()`    | Add, remove, or replace items                | Array of removed items |
| `sort()`      | Sort items in place                          | Same array, sorted    |
| `reverse()`   | Reverse item order in place                  | Same array, reversed  |
| `fill()`      | Replace a range with one value               | Same array, filled    |
| `copyWithin()` | Copy part of an array to another position   | Same array, modified  |

### Methods that do not mutate the original array

| Method         | Purpose                                  | What it returns       |
| -------------- | ---------------------------------------- | --------------------- |
| `slice()`      | Extract a portion                        | New array             |
| `concat()`     | Combine arrays/values                    | New array             |
| `map()`        | Transform every item                     | New array             |
| `filter()`     | Keep items that pass a condition         | New array             |
| `flat()`       | Flatten nested arrays                    | New array             |
| `flatMap()`    | Map, then flatten one level              | New array             |
| `forEach()`    | Run a function for each item             | `undefined`           |
| `find()`       | Find the first matching item             | Item or `undefined`   |
| `findIndex()`  | Find the first matching item's index     | Index or `-1`         |
| `includes()`   | Check whether a value exists             | Boolean               |
| `indexOf()`    | Find a value's first index               | Index or `-1`         |
| `some()`       | Check whether at least one item passes   | Boolean               |
| `every()`      | Check whether all items pass             | Boolean               |
| `reduce()`     | Combine items into one result            | Accumulator/result    |
| `join()`       | Convert items into a string              | String                |
| `toSorted()`   | Return a sorted copy                     | New array             |
| `toReversed()` | Return a reversed copy                   | New array             |
| `toSpliced()`  | Return a copy with items added/removed   | New array             |
| `with()`       | Return a copy with one index replaced    | New array             |

---

## 3. Adding and removing items

### `push()` — add at the end

**Mutable**

```javascript
const fruits = ["apple", "banana"];

const length = fruits.push("mango", "orange");

console.log(fruits); // ["apple", "banana", "mango", "orange"]
console.log(length); // 4
```

**Remember:** `push()` changes the original array and returns its new length.

### `pop()` — remove from the end

**Mutable**

```javascript
const fruits = ["apple", "banana", "mango"];

const removed = fruits.pop();

console.log(removed); // "mango"
console.log(fruits);  // ["apple", "banana"]
```

### `unshift()` — add at the beginning

**Mutable**

```javascript
const numbers = [20, 30];

numbers.unshift(10);

console.log(numbers); // [10, 20, 30]
```

### `shift()` — remove from the beginning

**Mutable**

```javascript
const numbers = [10, 20, 30];

const removed = numbers.shift();

console.log(removed); // 10
console.log(numbers); // [20, 30]
```

### `splice()` — add, remove, or replace

**Mutable**

**Syntax:** `array.splice(start, deleteCount, item1, item2, ...)`

```javascript
const fruits = ["apple", "banana", "mango", "orange"];

// At index 1, remove 1 item and insert "grapes"
const removed = fruits.splice(1, 1, "grapes");

console.log(removed); // ["banana"]
console.log(fruits);  // ["apple", "grapes", "mango", "orange"]
```

More examples:

```javascript
const a = [10, 20, 30, 40];

a.splice(1, 2);       // Remove 2 items from index 1
console.log(a);       // [10, 40]

a.splice(1, 0, 50);   // Insert 50 at index 1; remove 0
console.log(a);       // [10, 50, 40]
```

> **Common interview distinction:** `splice()` mutates the original array; `slice()` does not.

---

## 4. Extracting and combining arrays

### `slice()` — copy a portion

**Immutable**

**Syntax:** `array.slice(start, end)` — `end` is excluded.

```javascript
const numbers = [10, 20, 30, 40, 50];

const part = numbers.slice(1, 4);

console.log(part);    // [20, 30, 40]
console.log(numbers); // [10, 20, 30, 40, 50]
```

Useful details:

- `slice(2)` copies from index 2 to the end.
- `slice()` makes a shallow copy of the whole array.
- Negative indexes count from the end: `slice(-2)`.

### `concat()` — combine arrays

**Immutable**

```javascript
const first = [1, 2];
const second = [3, 4];

const combined = first.concat(second);

console.log(combined); // [1, 2, 3, 4]
console.log(first);    // [1, 2]
```

Alternative:

```javascript
const combined = [...first, ...second];
```

---

## 5. Transforming and selecting items

For these examples:

```javascript
const numbers = [1, 2, 3, 4, 5];
```

### `map()` — transform every item

**Immutable**

Returns a new array with one result for each original item.

```javascript
const doubled = numbers.map(function (num) {
    return num * 2;
});

console.log(doubled); // [2, 4, 6, 8, 10]
console.log(numbers); // [1, 2, 3, 4, 5]
```

Short arrow-function version:

```javascript
const doubled = numbers.map(num => num * 2);
```

**Use it when:** you want to convert every item into something else.

### `filter()` — select matching items

**Immutable**

Returns a new array containing only items for which the callback returns `true`.

```javascript
const evenNumbers = numbers.filter(function (num) {
    return num % 2 === 0;
});

console.log(evenNumbers); // [2, 4]
console.log(numbers);     // [1, 2, 3, 4, 5]
```

Short version:

```javascript
const evenNumbers = numbers.filter(num => num % 2 === 0);
```

**Use it when:** you want to keep only items that satisfy a condition.

### `forEach()` — perform an action for each item

**Non-mutating by itself**

```javascript
numbers.forEach(function (num) {
    console.log(num);
});
```

- Returns `undefined`; it does not create a transformed array.
- It does not mutate the array by itself.
- The callback can still mutate the array or its objects if you write code that does so.

### `flat()` — flatten nested arrays

**Immutable**

```javascript
const nested = [1, 2, [3, 4], [5, 6]];

const flattened = nested.flat();

console.log(flattened); // [1, 2, 3, 4, 5, 6]
console.log(nested);    // [1, 2, [3, 4], [5, 6]]
```

Choose flattening depth:

```javascript
const values = [1, [2, [3, [4]]]];

console.log(values.flat());         // [1, 2, [3, [4]]]
console.log(values.flat(2));        // [1, 2, 3, [4]]
console.log(values.flat(Infinity)); // [1, 2, 3, 4]
```

### `flatMap()` — map and flatten one level

**Immutable**

```javascript
const numbers = [1, 2, 3];

const result = numbers.flatMap(num => [num, num * 2]);

console.log(result); // [1, 2, 2, 4, 3, 6]
```

---

## 6. Searching and checking

### `find()` — return the first matching item

**Non-mutating**

```javascript
const numbers = [5, 12, 8, 20];

const result = numbers.find(num => num > 10);

console.log(result); // 12
```

Returns the item itself, or `undefined` if nothing matches.

### `findIndex()` — return the first matching index

**Non-mutating**

```javascript
const numbers = [5, 12, 8, 20];

const index = numbers.findIndex(num => num > 10);

console.log(index); // 1
```

Returns `-1` if no item matches.

### `includes()` — check whether a value exists

**Non-mutating**

```javascript
const fruits = ["apple", "banana", "mango"];

console.log(fruits.includes("banana")); // true
console.log(fruits.includes("grapes")); // false
```

### `indexOf()` — find a value's index

**Non-mutating**

```javascript
const fruits = ["apple", "banana", "mango", "banana"];

console.log(fruits.indexOf("banana")); // 1
console.log(fruits.indexOf("grapes")); // -1
```

`indexOf()` returns the first matching index.

### `some()` — does at least one item pass?

**Non-mutating**

```javascript
const numbers = [1, 3, 5, 8];

const hasEven = numbers.some(num => num % 2 === 0);

console.log(hasEven); // true
```

### `every()` — do all items pass?

**Non-mutating**

```javascript
const numbers = [2, 4, 6, 8];

const allEven = numbers.every(num => num % 2 === 0);

console.log(allEven); // true
```

**Quick difference:**

- `some()` → at least one item must pass.
- `every()` → every item must pass.

---
<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/8c6b60e9-f563-400a-a717-20a783da3d7d" />


## 7. Reducing and converting

### `reduce()` — combine an array into one result

**Non-mutating by itself**

**Syntax:** `array.reduce((accumulator, currentValue) => ..., initialValue)`

```javascript
const numbers = [10, 20, 30, 40];

const total = numbers.reduce(function (sum, num) {
    return sum + num;
}, 0);

console.log(total); // 100
```

How it works:

| Step  | `sum` (accumulator) | `num` (current item) | Returned sum |
| ----- | ------------------: | -------------------: | -----------: |
| Start |                   0 |                    — |            0 |
| 1     |                   0 |                   10 |           10 |
| 2     |                  10 |                   20 |           30 |
| 3     |                  30 |                   30 |           60 |
| 4     |                  60 |                   40 |          100 |

Short version:

```javascript
const total = numbers.reduce((sum, num) => sum + num, 0);
```

**Use it when:** you want a total, product, grouped object, or another single accumulated result.

> Supplying an initial value (such as `0`) is usually safer, especially when the array might be empty.

### `join()` — convert an array into a string

**Non-mutating**

```javascript
const words = ["JavaScript", "is", "fun"];

const sentence = words.join(" ");

console.log(sentence); // "JavaScript is fun"
console.log(words);    // ["JavaScript", "is", "fun"]
```

Other separators:

```javascript
[1, 2, 3].join("-"); // "1-2-3"
[1, 2, 3].join("");  // "123"
```

---

## 8. Sorting and reversing

### `sort()` — sort the original array

**Mutable**

```javascript
const names = ["Ravi", "Amit", "Kiran"];

names.sort();

console.log(names); // ["Amit", "Kiran", "Ravi"]
```

**Important:** By default, `sort()` compares values as strings. For numbers, provide a comparator:

```javascript
const numbers = [40, 5, 100, 20];

numbers.sort((a, b) => a - b); // Ascending
console.log(numbers); // [5, 20, 40, 100]

numbers.sort((a, b) => b - a); // Descending
console.log(numbers); // [100, 40, 20, 5]
```

### `reverse()` — reverse the original array

**Mutable**

```javascript
const numbers = [1, 2, 3, 4];

numbers.reverse();

console.log(numbers); // [4, 3, 2, 1]
```

### Modern non-mutating alternatives

These methods return a new array and leave the original unchanged:

```javascript
const numbers = [40, 5, 100, 20];

const sorted = numbers.toSorted((a, b) => a - b);
console.log(sorted);  // [5, 20, 40, 100]
console.log(numbers); // [40, 5, 100, 20]

const reversed = numbers.toReversed();
console.log(reversed); // [20, 100, 5, 40]
```

> `toSorted()` and `toReversed()` are modern JavaScript methods. For older environments, use a copy first: `[...numbers].sort(...)` or `[...numbers].reverse()`.

---

## 9. Other useful mutating methods

### `fill()` — fill a range with a value

**Mutable**

```javascript
const numbers = [1, 2, 3, 4, 5];

numbers.fill(0, 1, 4);

console.log(numbers); // [1, 0, 0, 0, 5]
```

The end index is excluded. `fill()` changes the original array.

### `copyWithin()` — copy array elements within the same array

**Mutable**

```javascript
const letters = ["a", "b", "c", "d", "e"];

letters.copyWithin(0, 3);

console.log(letters); // ["d", "e", "c", "d", "e"]
```

Syntax: `array.copyWithin(target, start, end)`.

---

## 10. Modern non-mutating update methods

### `toSpliced()` — non-mutating version of `splice()`

**Immutable**

```javascript
const fruits = ["apple", "banana", "mango"];

const updated = fruits.toSpliced(1, 1, "grapes");

console.log(updated); // ["apple", "grapes", "mango"]
console.log(fruits);  // ["apple", "banana", "mango"]
```

### `with()` — create a copy with one index changed

**Immutable**

```javascript
const fruits = ["apple", "banana", "mango"];

const updated = fruits.with(1, "grapes");

console.log(updated); // ["apple", "grapes", "mango"]
console.log(fruits);  // ["apple", "banana", "mango"]
```

---

## 11. Commonly confused methods

| Pair                        | Difference                                                                 |
| --------------------------- | -------------------------------------------------------------------------- |
| `slice()` vs `splice()`     | `slice()` copies a portion; `splice()` changes the original array.        |
| `map()` vs `forEach()`      | `map()` returns a new array; `forEach()` returns `undefined`.             |
| `find()` vs `filter()`      | `find()` returns the first matching item; `filter()` returns all matching items in a new array. |
| `some()` vs `every()`       | `some()` checks at least one; `every()` checks all.                       |
| `includes()` vs `indexOf()` | `includes()` returns `true`/`false`; `indexOf()` returns an index or `-1`. |
| `sort()` vs `toSorted()`    | `sort()` changes the original; `toSorted()` returns a sorted copy.        |
| `reverse()` vs `toReversed()` | `reverse()` changes the original; `toReversed()` returns a reversed copy. |

---

## 12. Quick revision: mutability checklist

| Mutable (changes original) | Non-mutating (keeps original unchanged) |
| -------------------------- | --------------------------------------- |
| `push()`                   | `slice()`                               |
| `pop()`                    | `concat()`                              |
| `shift()`                  | `map()`                                 |
| `unshift()`                | `filter()`                              |
| `splice()`                 | `flat()`                                |
| `sort()`                   | `flatMap()`                             |
| `reverse()`                | `forEach()`\*                           |
| `fill()`                   | `find()`                                |
| `copyWithin()`             | `findIndex()`                           |
|                            | `includes()`                            |
|                            | `indexOf()`                             |
|                            | `some()`                                |
|                            | `every()`                               |
|                            | `reduce()`\*                            |
|                            | `join()`                                |
|                            | `toSorted()`                            |
|                            | `toReversed()`                          |
|                            | `toSpliced()`                           |
|                            | `with()`                                |

\* `forEach()` and `reduce()` do not mutate the array by themselves, but code inside their callbacks can mutate it.

---

> **One-line memory trick:** `map` transforms, `filter` selects, `find` finds one, `some` checks one-or-more, `every` checks all, and `reduce` combines.

---
| Topic: JavaScript Array Utility Methods</sub>



<img width="260" height="260" alt="image" src="https://github.com/user-attachments/assets/4a337a4e-54e9-4dfa-b6de-a77dff404104" />

