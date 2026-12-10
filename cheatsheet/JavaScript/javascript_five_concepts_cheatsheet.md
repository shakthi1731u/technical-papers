# JavaScript – Spread, Template Literals, Default Parameters, Destructuring and Closures

## 1. Spread Operator (`...`)

The spread operator expands elements of an array or properties of an object.

### Copy an array

```javascript
const original = [10, 20, 30];
const copied = [...original];

copied.push(40);

console.log(copied);   // [10, 20, 30, 40]
console.log(original); // [10, 20, 30]
```

### Combine arrays

```javascript
const frontend = ["HTML", "CSS"];
const backend = ["Node.js", "Express"];

const skills = [...frontend, ...backend];

console.log(skills);
// ["HTML", "CSS", "Node.js", "Express"]
```

### Add elements while copying

```javascript
const numbers = [20, 30];
const updated = [10, ...numbers, 40];

console.log(updated); // [10, 20, 30, 40]
```

### Copy and update an object

```javascript
const person = { name: "Sam", age: 22 };

const updatedPerson = {
    ...person,
    age: 23,
    city: "Bengaluru"
};

console.log(updatedPerson);
// { name: "Sam", age: 23, city: "Bengaluru" }

console.log(person);
// { name: "Sam", age: 22 }
```

If the same property appears more than once, the value on the right wins.

### Pass array values as function arguments

```javascript
const numbers = [10, 20];

function add(a, b) {
    return a + b;
}

console.log(add(...numbers)); // 30
```

### Important: spread makes a shallow copy

Nested objects are still shared references.

```javascript
const original = {
    name: "Sam",
    address: { city: "Bengaluru" }
};

const copied = { ...original };

copied.name = "John";
copied.address.city = "Chennai";

console.log(original.name);         // "Sam"
console.log(original.address.city); // "Chennai"
```

The top-level object was copied, but the nested `address` object is shared.

---

## 2. Template Literals

Template literals use backticks (`` ` ``). We can insert variables and expressions using `${}`.

### Insert variables

```javascript
const name = "Sam";
const age = 22;

const message = `My name is ${name} and I am ${age} years old.`;

console.log(message);
// My name is Sam and I am 22 years old.
```

### Use expressions

```javascript
const price = 100;
const quantity = 3;

const message = `Total amount: ${price * quantity}`;

console.log(message); // Total amount: 300
```

### Multi-line strings

```javascript
const userDetails = `
Name: Sam
Age: 22
City: Bengaluru
`;

console.log(userDetails);
```

### Call a function inside a template literal

```javascript
function getFullName(firstName, lastName) {
    return `${firstName} ${lastName}`;
}

const message = `Welcome, ${getFullName("Sam", "Kumar")}`;

console.log(message); // Welcome, Sam Kumar
```

---

## 3. Default Parameters

Default parameters provide a fallback value when an argument is missing or `undefined`.

### Basic example

```javascript
function greet(name = "Guest") {
    console.log(`Hello ${name}`);
}

greet("Sam"); // Hello Sam
greet();      // Hello Guest
```

### Passing `undefined` and `null`

```javascript
function greet(name = "Guest") {
    console.log(`Hello ${name}`);
}

greet(undefined); // Hello Guest
greet(null);      // Hello null
```

`null` does not activate the default value.

### Multiple default parameters

```javascript
function calculateTotal(price = 100, quantity = 1) {
    return price * quantity;
}

console.log(calculateTotal());       // 100
console.log(calculateTotal(200));    // 200
console.log(calculateTotal(200, 3)); // 600
```

---

## 4. Destructuring

Destructuring extracts values from arrays or properties from objects and stores them in variables.

### Array destructuring

```javascript
const numbers = [10, 20, 30];

const [first, second, third] = numbers;

console.log(first);  // 10
console.log(second); // 20
console.log(third);  // 30
```

### Skip values

```javascript
const numbers = [10, 20, 30];

const [first, , third] = numbers;

console.log(first); // 10
console.log(third); // 30
```

### Default values in array destructuring

```javascript
const numbers = [10];

const [first, second = 50] = numbers;

console.log(first);  // 10
console.log(second); // 50
```

### Object destructuring

By default, variable names should match the object property names.

```javascript
const person = {
    name: "Sam",
    age: 22,
    city: "Bengaluru"
};

const { name, age, city } = person;

console.log(name); // Sam
console.log(age);  // 22
console.log(city); // Bengaluru
```

### Rename variables

```javascript
const person = { name: "Sam", age: 22 };

const { name: personName, age: personAge } = person;

console.log(personName); // Sam
console.log(personAge);  // 22
```

### Default values in object destructuring

```javascript
const person = { name: "Sam" };

const { name, city = "Bengaluru" } = person;

console.log(name); // Sam
console.log(city); // Bengaluru
```

### Destructuring in function parameters

```javascript
function displayPerson({ name, age }) {
    console.log(`Name: ${name}`);
    console.log(`Age: ${age}`);
}

const person = { name: "Sam", age: 22 };

displayPerson(person);
```

### Nested destructuring

```javascript
const employee = {
    name: "Sam",
    address: {
        city: "Bengaluru",
        state: "Karnataka"
    }
};

const {
    address: { city, state }
} = employee;

console.log(city);  // Bengaluru
console.log(state); // Karnataka
```

---

## 5. Closures

A closure happens when an inner function remembers and can access variables from its outer function, even after the outer function has finished running.

### Basic example

```javascript
function outerFunction() {
    const message = "Hello from outer function";

    function innerFunction() {
        console.log(message);
    }

    return innerFunction;
}

const result = outerFunction();

result(); // Hello from outer function
```

Here:

1. `outerFunction()` creates the `message` variable.
2. It returns `innerFunction`.
3. `outerFunction()` finishes running.
4. `innerFunction` still remembers `message`.

That is a closure.

### Closure with a counter

```javascript
function createCounter() {
    let count = 0;

    return function() {
        count++;
        return count;
    };
}

const counter = createCounter();

console.log(counter()); // 1
console.log(counter()); // 2
console.log(counter()); // 3
```

The `count` variable is not directly accessible from outside, but the returned function can access and update it.

### Separate closures maintain separate values

```javascript
function createCounter() {
    let count = 0;

    return function() {
        count++;
        return count;
    };
}

const firstCounter = createCounter();
const secondCounter = createCounter();

console.log(firstCounter());  // 1
console.log(firstCounter());  // 2

console.log(secondCounter()); // 1
console.log(secondCounter()); // 2
```

Each call to `createCounter()` creates a separate `count` variable.

### Practical use: keeping a value private

```javascript
function createBankAccount(initialBalance) {
    let balance = initialBalance;

    return {
        deposit(amount) {
            balance += amount;
            return balance;
        },

        getBalance() {
            return balance;
        }
    };
}

const account = createBankAccount(1000);

console.log(account.getBalance()); // 1000
console.log(account.deposit(500)); // 1500
console.log(account.getBalance()); // 1500

console.log(account.balance); // undefined
```

The `balance` variable cannot be accessed directly from outside. It can only be accessed through the returned methods.

---

## Quick Revision

| Topic | Main use |
|---|---|
| Spread operator | Expand array elements or object properties |
| Template literals | Build strings using variables and expressions |
| Default parameters | Provide fallback values for function parameters |
| Destructuring | Extract values from arrays and objects |
| Closures | Let an inner function remember variables from its outer function |
