# JavaScript Technical Paper – Revision Cheatsheet

## 1. JavaScript Data Types

**Primitive:** `string`, `number`, `boolean`, `undefined`, `null`, `bigint`, `symbol`.

**Non-primitive:** objects. Arrays and functions are also objects.

```javascript
let name = "Sam";
let age = 22;
let active = true;
let result;
let selected = null;
let big = 12345678901234567890n;
let id = Symbol("id");

const person = { name: "Sam", age: 22 };
const skills = ["HTML", "CSS", "JavaScript"];
```

`typeof null` returns `"object"` (a historical JavaScript quirk).

## 2. Scope in JavaScript

Scope decides where a variable can be accessed.

- **Global:** available throughout the script, subject to the environment.
- **Function:** available inside the function.
- **Block:** available inside `{ }`; `let` and `const` are block-scoped.

```javascript
const company = "ABC";

function showDetails() {
    const name = "Sam";

    if (true) {
        let age = 22;
        console.log(age);
    }

    // console.log(age); // ReferenceError
}
```

## 3. `let`, `var` and `const`

| Keyword | Scope | Reassign? | Redeclare in same scope? |
|---|---|---|---|
| `var` | Function | Yes | Yes |
| `let` | Block | Yes | No |
| `const` | Block | No | No |

```javascript
let age = 22;
age = 23;

const name = "Sam";
// name = "John"; // TypeError

var city = "Bengaluru";
```

Use `const` by default and `let` when reassignment is needed. Avoid `var`.

`const` prevents reassignment, not changes to an object or array stored in it.

```javascript
const user = { name: "Sam" };
user.name = "John"; // Allowed
// user = {};       // Not allowed
```

## 4. Why We Must Not Use `var`

- It is not block-scoped.
- It can be redeclared in the same scope.
- Its hoisting behaviour can make code harder to follow.
- It can cause unexpected results in loops and conditions.

```javascript
if (true) {
    var message = "Hello";
}
console.log(message); // "Hello"

if (true) {
    let anotherMessage = "Hi";
}
// console.log(anotherMessage); // ReferenceError
```

## 5. Why Using Global Variables Is Bad

Global variables can be accessed or changed from many parts of a program.

- Any part of the code can accidentally change the value.
- It is difficult to find where a value was changed.
- Different parts of the program may use the same name.
- Code becomes harder to test and maintain.

```javascript
function addPrice(total, price) {
    return total + price;
}

const newTotal = addPrice(100, 50);
```

Prefer local variables and pass values to functions.

## 6. Truthy and Falsy Values

Truthy values behave like `true` in conditions. Falsy values behave like `false`.

Falsy values: `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`.

Everything else is truthy, including `[]` and `{}`.

```javascript
if ("hello") {
    console.log("Truthy");
}

if ([]) {
    console.log("An empty array is truthy");
}
```

## 7. Function Hoisting

Function declarations can be called before their declaration in the same scope.

```javascript
greet();

function greet() {
    console.log("Hello");
}
```

Function expressions assigned to `let` or `const` cannot be used before initialization.

```javascript
// greet(); // ReferenceError
const greet = function() {
    console.log("Hello");
};
```

## 8. What Happens When a Function Does Not Have a `return`?

It returns `undefined` by default.

```javascript
function greet() {
    console.log("Hello");
}

const result = greet();
console.log(result); // undefined
```

`console.log()` displays a value; it does not return that value from the function.

## 9. Different Ways of Declaring a Function

**Function declaration**

```javascript
function add(a, b) {
    return a + b;
}
```

**Function expression**

```javascript
const add = function(a, b) {
    return a + b;
};
```

**Arrow function**

```javascript
const add = (a, b) => a + b;
```

**IIFE (Immediately Invoked Function Expression)**

```javascript
(function() {
    console.log("Runs immediately");
})();
```

## 10. Pass by Value and Objects in JavaScript

JavaScript always passes arguments by value.

- For primitives, the function receives a copy of the value.
- For objects and arrays, the copied value is a reference to the same object. The function can change the object's contents.
- Reassigning the parameter does not change the caller's variable.

```javascript
function changeAge(age) {
    age = 30;
}
let myAge = 22;
changeAge(myAge);
console.log(myAge); // 22
```

```javascript
function changeName(user) {
    user.name = "John";
}
const person = { name: "Sam" };
changeName(person);
console.log(person.name); // "John"
```

## 11. Different Types of Loops

**Standard `for`:** useful when we need an index or a fixed number of iterations.

```javascript
for (let i = 0; i < 5; i++) {
    console.log(i);
}
```

**`for...in`:** loops through enumerable property keys of an object. Usually avoid it for arrays.

```javascript
const person = { name: "Sam", age: 22 };
for (const key in person) {
    console.log(key, person[key]);
}
```

**`for...of`:** loops through values of an iterable such as an array or string.

```javascript
for (const name of ["Sam", "John"]) {
    console.log(name);
}
```

**`forEach()`:** runs a callback for every array item. It returns `undefined` and cannot be stopped with `break`.

```javascript
[1, 2, 3].forEach(number => console.log(number));
```

**`while`:** runs while the condition is true.

```javascript
let count = 0;
while (count < 3) {
    console.log(count);
    count++;
}
```

## 12. Searching MDN

MDN (Mozilla Developer Network) documents JavaScript, HTML, CSS and web APIs.

- Search for the exact method or concept, such as `Array.prototype.map`.
- Read the description and syntax.
- Check examples, return values and parameters.
- Check whether the method changes the original data.
- Try the example in your own code.

https://developer.mozilla.org/

## 13. Popular Array Utility Methods

Assume:

```javascript
const numbers = [10, 20, 30, 40];
```

### Basics

| Method | What it does | Mutates original? |
|---|---|---|
| `pop()` | Removes and returns last item | Yes |
| `push()` | Adds items at the end; returns new length | Yes |
| `concat()` | Combines arrays into a new array | No |
| `slice()` | Copies a selected portion | No |
| `splice()` | Adds, removes or replaces items | Yes |
| `join()` | Joins items into a string | No |
| `flat()` | Flattens nested arrays into a new array | No |

```javascript
let items = [10, 20, 30];
items.pop();                  // removes 30
items.push(40);               // adds 40
items.concat([50, 60]);       // [10, 20, 40, 50, 60]
items.slice(0, 2);            // [10, 20]
items.splice(1, 1);           // removes item at index 1
items.join("-");              // "10-40"
[1, [2, 3]].flat();           // [1, 2, 3]
```

### Finding

| Method | What it does | Mutates original? |
|---|---|---|
| `find()` | Returns first matching element | No |
| `indexOf()` | Returns first matching index or `-1` | No |
| `includes()` | Checks whether a value exists | No |
| `findIndex()` | Returns first matching index or `-1` | No |

```javascript
const values = [10, 20, 30, 40];
values.find(num => num > 20);       // 30
values.indexOf(20);                 // 1
values.includes(30);                // true
values.findIndex(num => num > 20);  // 2
```

### Higher-order methods

| Method | What it does | Mutates original? |
|---|---|---|
| `forEach()` | Runs a callback for each item; returns `undefined` | No, not by itself |
| `filter()` | Returns items that pass a condition | No |
| `map()` | Transforms each item into a new array | No |
| `reduce()` | Combines items into one result | No, not by itself |
| `sort()` | Sorts the array | Yes |

```javascript
const values = [1, 2, 3, 4];

values.forEach(num => console.log(num));

const even = values.filter(num => num % 2 === 0); // [2, 4]
const doubled = values.map(num => num * 2);       // [2, 4, 6, 8]
const total = values.reduce((sum, num) => sum + num, 0); // 10

const scores = [30, 5, 100];
scores.sort((a, b) => a - b); // [5, 30, 100]
```

`sort()` changes the original array. Use `toSorted()` for a sorted copy where supported.

### Array method chaining

The result of one method becomes the input for the next.

```javascript
const values = [1, 2, 3, 4, 5, 6];

const result = values
    .filter(num => num % 2 === 0)
    .map(num => num * 10);

console.log(result); // [20, 40, 60]
```

## 14. Popular String Utility Methods

Strings are immutable. String methods return a new string; they do not change the original string.

```javascript
const message = "  Hello JavaScript  ";

message.toUpperCase();          // "  HELLO JAVASCRIPT  "
message.toLowerCase();          // "  hello javascript  "
message.trim();                 // "Hello JavaScript"
message.includes("Java");       // true
message.startsWith("  He");     // true
message.endsWith("  ");         // true
message.slice(2, 7);            // "Hello"
message.replace("Hello", "Hi"); // "  Hi JavaScript  "
message.split(" ");             // creates an array
```

Other useful methods:

- `charAt(index)` – gets the character at an index.
- `indexOf(value)` – finds the first index.
- `repeat(count)` – repeats a string.
- `substring(start, end)` – gets part of a string.

## 15. Popular Object Utility Methods

Objects are mutable. Some methods return new values; others change their target object.

```javascript
const person = { name: "Sam", age: 22 };
```

| Method | What it does | Changes original? |
|---|---|---|
| `Object.keys()` | Returns an array of keys | No |
| `Object.values()` | Returns an array of values | No |
| `Object.entries()` | Returns key-value pairs | No |
| `Object.assign()` | Copies properties into a target | Yes, target changes |
| `Object.hasOwn()` | Checks for an own property | No |
| `Object.freeze()` | Prevents adding, removing or changing own properties | Locks object |
| `Object.fromEntries()` | Creates an object from key-value pairs | Creates new object |

```javascript
Object.keys(person);    // ["name", "age"]
Object.values(person);  // ["Sam", 22]
Object.entries(person); // [["name", "Sam"], ["age", 22]]

Object.hasOwn(person, "name"); // true

const updated = Object.assign({}, person, { city: "Bengaluru" });

const newPerson = Object.fromEntries([
    ["name", "John"],
    ["age", 25]
]);
```

`Object.freeze()` is shallow. Nested objects are not automatically frozen.

## 16. When to Use `forEach()`, `map()`, `filter()` and `reduce()`

- `forEach()` – perform an action for every item, such as printing.
- `map()` – transform every item and get a new array.
- `filter()` – keep only items that match a condition.
- `reduce()` – combine items into one result, such as a sum or grouped object.

```javascript
const prices = [100, 200, 300];

prices.forEach(price => console.log(price));
const withTax = prices.map(price => price * 1.18);
const expensive = prices.filter(price => price > 150);
const total = prices.reduce((sum, price) => sum + price, 0);
```

Choose the method based on the result you need. Don't use `forEach()` when you need a new array.

## 17. Mutable and Immutable Methods

- **Mutable:** changes the original array or object.
- **Non-mutating:** does not change the original; returns a result instead.

Examples:

- Array mutating methods: `push()`, `pop()`, `splice()`, `sort()`.
- Array non-mutating methods: `map()`, `filter()`, `slice()`, `concat()`, `flat()`.
- Strings are immutable.
- Object methods vary: `Object.assign()` changes its target; `Object.keys()` returns a new array.

```javascript
const numbers = [30, 10, 20];
const sortedNumbers = [...numbers].sort((a, b) => a - b);

console.log(numbers);       // [30, 10, 20]
console.log(sortedNumbers); // [10, 20, 30]
```

## 18. Error Handling – `try...catch`

Use `try...catch` to handle errors.

```javascript
try {
    const result = JSON.parse("{ invalid json }");
    console.log(result);
} catch (error) {
    console.error(error.message);
}
```

- `try` contains code that may cause an error.
- `catch` runs if an error is thrown.
- `finally` runs whether an error occurs or not.

```javascript
try {
    console.log("Trying something");
} catch (error) {
    console.error(error.message);
} finally {
    console.log("This always runs");
}
```

## 19. Throwing Errors

Use `throw` when a situation should be treated as an error.

```javascript
function divide(a, b) {
    if (b === 0) {
        throw new Error("Cannot divide by zero");
    }
    return a / b;
}
```

### `throw new Error("message")` vs `throw "message"`

- `new Error()` creates an Error object with a message and stack trace.
- Throwing a string throws only a string value.
- Prefer `throw new Error()` because it gives better debugging information.

```javascript
throw new Error("Something went wrong");
```

## 20. Importance of the `catch` Block

- It lets us handle errors instead of leaving them unhandled.
- It helps us show a useful message or take another action.
- It gives us access to the error object for debugging.
- It can prevent a failed operation from unexpectedly stopping other work.

Don't use an empty `catch` block. Handle or log the error appropriately.

## 21. Reading Error Messages and Stack Traces

When an error happens, read the complete error.

1. **Error type:** for example, `TypeError`, `ReferenceError` or `SyntaxError`.
2. **Message:** what went wrong?
3. **File and line number:** where did it happen?
4. **Stack trace:** which function calls led to the error?
5. **Your code:** inspect the line and the values passed to it.

```text
TypeError: Cannot read properties of undefined
    at printName (app.js:5:18)
    at main (app.js:10:1)
```

This says the error happened inside `printName`, at line 5 of `app.js`. `main` called that function.

**Practice:** For the next two weeks, read error messages and stack traces every day. Create small examples that cause different errors, find the cause and fix them.

## 22. Spread Operator (`...`)

Spread expands values from an array or object.

```javascript
const first = [1, 2, 3];
const copy = [...first];

const second = [4, 5];
const combined = [...first, ...second];

const person = { name: "Sam", age: 22 };
const updatedPerson = { ...person, age: 23 };
```

Spread makes a shallow copy. Nested objects are still shared references.

## 23. Template Literals

Template literals use backticks and `${}` to insert variables or expressions. They also support multi-line strings.

```javascript
const name = "Sam";
const age = 22;

const message = `My name is ${name} and I am ${age} years old.`;
```

## 24. Default Parameters

Default parameters provide a value when an argument is missing or `undefined`.

```javascript
function greet(name = "Guest") {
    console.log(`Hello ${name}`);
}

greet();       // Hello Guest
greet("Sam");  // Hello Sam
```

Passing `null` does not use the default value.

## 25. Destructuring

Destructuring extracts values from arrays or properties from objects.

```javascript
const numbers = [10, 20, 30];
const [first, second] = numbers;

const person = { name: "Sam", age: 22 };
const { name, age } = person;

// Rename a variable
const { name: personName } = person;

// Set a default value
const { city = "Bengaluru" } = person;
```

## 26. Closures

A closure happens when an inner function remembers variables from its outer function, even after the outer function has finished running.

```javascript
function counter() {
    let count = 0;

    return function() {
        count++;
        return count;
    };
}

const addOne = counter();

console.log(addOne()); // 1
console.log(addOne()); // 2
console.log(addOne()); // 3
```

The inner function still has access to `count`.

## 27. Arrow Functions vs Regular Functions

| Regular function | Arrow function |
|---|---|
| Has its own `this`, based on how it is called | Uses `this` from the surrounding scope |
| Can be used as a constructor with `new` | Cannot be used as a constructor |
| Has its own `arguments` object | Does not have its own `arguments` |
| Can be a function declaration | Used as an expression |

Use regular functions for methods when you need the method's own `this`. Arrow functions are useful for callbacks and short functions.

```javascript
function regularFunction() {
    console.log(this);
}

const arrowFunction = () => {
    console.log(this);
};
```

## 28. Difference Between `===` and `==`

- `==` compares values after type conversion when needed.
- `===` compares value and type without type conversion.

```javascript
console.log(5 == "5");  // true
console.log(5 === "5"); // false
```

Prefer `===` to avoid unexpected type conversion.

## 29. Why `value === undefined` Is Better Than `!value`

`!value` checks whether a value is falsy. It does not check only for `undefined`.

Falsy values include `0`, `false`, `""`, `null`, `undefined` and `NaN`.

```javascript
const count = 0;

if (!count) {
    console.log("This runs even though count is 0");
}

if (count === undefined) {
    console.log("Count is undefined");
}
```

Use the condition that matches what you actually want to check.

## 30. Difference Between `null` and `undefined`

- `undefined` usually means a value has not been assigned.
- `null` is used when we intentionally represent no value.

```javascript
let name;
console.log(name); // undefined

let selectedUser = null;
console.log(selectedUser); // null

typeof undefined; // "undefined"
typeof null;      // "object"
```

## 31. Importing and Exporting with `require` and `module.exports`

CommonJS is a module system used by Node.js.

`math.js`:

```javascript
function add(a, b) {
    return a + b;
}

function subtract(a, b) {
    return a - b;
}

module.exports = { add, subtract };
```

`app.js`:

```javascript
const math = require("./math");

console.log(math.add(10, 5));
console.log(math.subtract(10, 5));
```

`module.exports` decides what a file makes available. `require()` loads that exported value.

## 32. Different Console Methods

| Method | Use |
|---|---|
| `console.log()` | General output |
| `console.info()` | Information |
| `console.warn()` | Warning |
| `console.error()` | Error message |
| `console.table()` | Displays arrays or objects as a table |
| `console.clear()` | Clears the console |
| `console.time()` | Starts a timer |
| `console.timeEnd()` | Stops timer and displays elapsed time |
| `console.count()` | Counts how many times it is called |

```javascript
console.log("Application started");
console.info("User logged in");
console.warn("Low storage");
console.error("Something went wrong");

console.table([
    { name: "Sam", age: 22 },
    { name: "John", age: 25 }
]);

console.time("loop");
for (let i = 0; i < 1000; i++) {
    // Some work
}
console.timeEnd("loop");
```

## 33. Code Best Practices

### Indentation and formatting

- Keep indentation consistent.
- Use spaces and line breaks to make code readable.
- Keep related code together.
- Avoid writing the whole program in one line.

### Variable and function names

- Use meaningful names.
- Use `camelCase` for variables and functions.
- Choose names that explain what the value stores or what the function does.
- Avoid unclear names like `x`, `a1` or `temp` unless their meaning is obvious in a small scope.

```javascript
// Not clear
let x = 500;

// Better
let totalPrice = 500;
```

### Loop variable names

```javascript
// Less clear
for (const x of students) {
    console.log(x);
}

// Better
for (const student of students) {
    console.log(student);
}
```

### Other practices

- Use `const` by default and `let` when reassignment is needed.
- Avoid global variables.
- Avoid repeating code; create reusable functions.
- Keep functions focused on one task.
- Handle errors properly.
- Remove unused variables and unnecessary code.
- Use strict comparisons (`===`).
- Add comments when they explain why something is done.
- Keep code simple and easy to understand.

## 34. Passing Functions to Other Functions

Functions can be passed as arguments. The receiving function can call them when needed. These are called callbacks.

```javascript
function greet(name) {
    console.log(`Hello ${name}`);
}

function processUser(callback) {
    const userName = "Sam";
    callback(userName);
}

processUser(greet);
```

Don't add parentheses when you want to pass the function itself:

```javascript
processUser(greet);    // passes the function
// processUser(greet()); // calls it immediately
```

## 35. Named Functions vs Anonymous Functions

**Named function:** has a name.

```javascript
function greet() {
    console.log("Hello");
}

greet();
```

**Anonymous function:** has no name of its own. It can be assigned to a variable or passed as a callback.

```javascript
const greet = function() {
    console.log("Hello");
};

greet();
```

Named functions are useful when a function needs a clear name. Anonymous functions are often used for short callbacks or function expressions.

## 36. Variable Number of Arguments

The rest parameter `...` collects remaining arguments into an array.

```javascript
function addAll(...numbers) {
    let total = 0;

    for (const number of numbers) {
        total += number;
    }

    return total;
}

console.log(addAll(10, 20));      // 30
console.log(addAll(10, 20, 30));  // 60
```

The rest parameter must be the last parameter.

## 37. Debugging Strategies

1. Read the complete error message.
2. Check the file name and line number.
3. Read the stack trace to understand how the code reached that line.
4. Check variable values using `console.log()`.
5. Use `console.table()` for arrays of objects.
6. Check data types and unexpected `undefined` or `null` values.
7. Reproduce the issue with a small example.
8. Change one thing at a time and test again.
9. Use breakpoints and step through code in the debugger.
10. After fixing it, test normal cases and edge cases.

```javascript
function getUserName(user) {
    console.log("user:", user);
    console.log("name:", user.name);

    return user.name.toUpperCase();
}

getUserName({ name: "Sam" });
```

If this function fails, inspect `user` first. It may be `undefined`, or `name` may be missing.

Don't randomly change code until the error disappears. Understand why it happened and fix the actual cause.
