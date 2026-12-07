# JavaScript and CSS – AMA Questions

## 1. What is the difference between `flat()` and `flatMap()`?

- `flat()` is used to flatten nested arrays.
- `flatMap()` first maps each element and then flattens the result by one level.
- `flatMap()` is useful when one item needs to produce multiple items.

```javascript
const numbers = [1, 2, [3, 4]];
console.log(numbers.flat()); // [1, 2, 3, 4]

const values = [1, 2, 3];
console.log(values.flatMap(num => [num, num * 2]));
// [1, 2, 2, 4, 3, 6]
```

## 2. What is an arrow function?

An arrow function is a shorter way to write a function in JavaScript. It uses the `=>` syntax.

```javascript
const add = (a, b) => {
    return a + b;
};
```

For a single expression, we can write it even shorter:

```javascript
const add = (a, b) => a + b;
```

## 3. What property do we use to add a background image in CSS?

We use the `background-image` property.

```css
.container {
    background-image: url("image.jpg");
    background-size: cover;
    background-position: center;
}
```

## 4. What are the different types of CSS selectors?

CSS selectors are used to select HTML elements that we want to style.

- **Element selector:** selects elements by tag name.
```css
p { color: red; }
```

- **Class selector:** selects elements using a class name.
```css
.box { color: blue; }
```

- **ID selector:** selects an element using its ID.
```css
#header { background-color: black; }
```

- **Universal selector:** selects all elements.
```css
* { margin: 0; }
```

- **Grouping selector:** applies the same style to multiple selectors.
```css
h1, p { color: green; }
```

- **Attribute selector:** selects elements based on an attribute.
```css
input[type="text"] { border: 1px solid black; }
```

## 5. How can we add a property to an object literal?

We can add a property using dot notation or bracket notation.

```javascript
const person = {
    name: "John"
};

person.age = 23;
person["city"] = "Bengaluru";

console.log(person);
```

## 6. Syntax and example of a function that does not use a `return` statement

A function can perform an action without returning a value. For example, it can print something to the console.

```javascript
function greet(name) {
    console.log("Hello " + name);
}

greet("John");
```

If a function does not have a `return` statement, it returns `undefined` by default.

## 7. Explain DOM

DOM stands for **Document Object Model**.

When a browser loads an HTML page, it creates a tree-like structure of objects. JavaScript can use the DOM to access and change HTML elements, content, styles and attributes.

```javascript
document.getElementById("title").textContent = "Hello";
```

This changes the text of the element with the ID `title`.

## 8. What happens if an anonymous function is assigned to a variable?

An anonymous function is a function without a name. When we assign it to a variable, we can call it using that variable.

```javascript
const greet = function() {
    console.log("Hello");
};

greet();
```

Here, `greet` stores the function, so we can use `greet()` to call it.

## 9. What is the difference between `shift()` and `unshift()`?

- `shift()` removes the first element and returns it.
- `unshift()` adds one or more elements at the beginning and returns the new array length.

```javascript
let numbers = [2, 3, 4];

numbers.shift();
console.log(numbers); // [3, 4]

numbers.unshift(1);
console.log(numbers); // [1, 3, 4]
```

## 10. What is the use of asynchronous JavaScript?

Asynchronous JavaScript allows us to start tasks that take time, such as API calls or reading files, without blocking the rest of the program.

It helps the application remain responsive while waiting for those tasks to finish.

Common ways to handle asynchronous operations are:

- Callbacks
- Promises
- `async` and `await`

## 11. What is destructuring?

Destructuring is a way to extract values from arrays or properties from objects and store them in variables.

**Array destructuring:**

```javascript
const numbers = [10, 20, 30];
const [a, b] = numbers;

console.log(a); // 10
console.log(b); // 20
```

**Object destructuring:**

```javascript
const person = {
    name: "John",
    age: 23
};

const { name, age } = person;

console.log(name); // John
console.log(age);  // 23
```

## 12. Explain API

API stands for **Application Programming Interface**.

It allows two applications to communicate with each other.

For example, a weather application can use a weather API to get current weather information from a server.

## 13. What is Temporal Dead Zone (TDZ)?

Temporal Dead Zone is the period between entering a scope and the point where a `let` or `const` variable is declared and initialized.

We cannot access the variable during this period. Trying to access it results in a `ReferenceError`.

```javascript
console.log(name); // ReferenceError

let name = "John";
```

The variable exists in the scope, but it cannot be accessed before its declaration is evaluated.
