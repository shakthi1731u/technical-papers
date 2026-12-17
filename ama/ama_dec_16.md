# JavaScript, HTTP, CSS and Python – AMA Cheatsheet

## 1. What is the Temporal Dead Zone (TDZ)?

The Temporal Dead Zone is the time between entering a scope and the line where a `let` or `const` variable is declared. Accessing the variable during this time causes a `ReferenceError`.

```javascript
console.log(name); // ReferenceError
let name = "Kiran";
```

`let` and `const` have a TDZ. `var` is hoisted and initialized with `undefined`, so it does not behave the same way.

## 2. How to remove an HTML element using JavaScript?

Use the `remove()` method.

```html
<p id="message">Hello</p>
```

```javascript
const message = document.getElementById("message");
message.remove();
```

You can also remove a child through its parent:

```javascript
const parent = document.getElementById("container");
const child = document.getElementById("message");

parent.removeChild(child);
```

`remove()` is the simpler modern approach.

## 3. Name some browser developer tools

Browser Developer Tools help inspect, debug and test web applications.

- **Elements / Inspector:** Inspect and edit HTML and CSS.
- **Console:** View logs and errors, and run JavaScript.
- **Sources / Debugger:** Set breakpoints and debug JavaScript.
- **Network:** Inspect requests, responses, headers and loading time.
- **Application / Storage:** Inspect cookies, local storage, session storage and service workers.
- **Performance:** Analyze page performance.
- **Lighthouse:** Check performance, accessibility, SEO and best practices.

Open DevTools in most browsers with `F12` or `Ctrl + Shift + I`.

## 4. How to convert a string to a number in JavaScript?

```javascript
const a = Number("42");       // 42
const b = parseInt("42", 10); // 42
const c = parseFloat("4.5");  // 4.5
const d = +"42";              // 42
```

- `Number()` converts the complete value. Invalid numeric strings return `NaN`.
- `parseInt()` reads an integer from the beginning of the string.
- `parseFloat()` reads a decimal number from the beginning.
- Unary `+` is a short way to convert a value to a number.

```javascript
Number("42px");       // NaN
parseInt("42px", 10); // 42
parseFloat("4.5px");  // 4.5

Number.isNaN(Number("hello")); // true
```

## 5. What is destructuring?

Destructuring lets us extract values from arrays or properties from objects and store them in variables.

**Array destructuring:**

```javascript
const numbers = [10, 20, 30];
const [first, second] = numbers;

console.log(first);  // 10
console.log(second); // 20
```

**Object destructuring:**

```javascript
const student = { name: "Kiran", age: 22 };
const { name, age } = student;

console.log(name); // Kiran
console.log(age);  // 22
```

We can rename variables and provide default values:

```javascript
const { name: studentName, city = "Bengaluru" } = student;
```

## 6. What are HTTP status codes?

HTTP status codes are numbers sent by the server in an HTTP response. They tell the client what happened to its request.

| Range | Meaning | Examples |
|---|---|---|
| `1xx` | Informational | `100 Continue` |
| `2xx` | Success | `200 OK`, `201 Created`, `204 No Content` |
| `3xx` | Redirection | `301 Moved Permanently`, `302 Found`, `304 Not Modified` |
| `4xx` | Client error | `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found` |
| `5xx` | Server error | `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable` |

Common distinctions:

- `401 Unauthorized`: Authentication is missing or invalid.
- `403 Forbidden`: The server understood the request but refuses access.
- `404 Not Found`: The requested resource was not found.
- `500 Internal Server Error`: Something went wrong on the server.

## 7. Explain the arguments of the `splice()` function

`splice()` changes an array by removing, replacing or adding elements.

```javascript
array.splice(start, deleteCount, item1, item2, ...);
```

1. **`start`** – The index where the change begins.
2. **`deleteCount`** – The number of elements to remove.
3. **`item1, item2, ...`** – Optional new elements to insert at the start index.

**Remove elements:**

```javascript
const numbers = [10, 20, 30, 40];
numbers.splice(1, 2);
console.log(numbers); // [10, 40]
```

**Add elements:**

```javascript
const values = [10, 20, 30];
values.splice(1, 0, 15, 18);
console.log(values); // [10, 15, 18, 20, 30]
```

**Replace an element:**

```javascript
const items = [10, 20, 30];
items.splice(1, 1, 25);
console.log(items); // [10, 25, 30]
```

`splice()` modifies the original array and returns an array containing the removed elements. `slice()` does not modify the original array.

## 8. What happens if we throw an error inside `.then()`?

If a callback passed to `.then()` throws an error, the promise returned by that `.then()` becomes rejected. The next matching `.catch()` handles the error.

```javascript
Promise.resolve("Success")
  .then((value) => {
    console.log(value);
    throw new Error("Something went wrong");
  })
  .then(() => {
    console.log("This will not run");
  })
  .catch((error) => {
    console.log(error.message);
  });
```

Output:

```text
Success
Something went wrong
```

The error moves down the promise chain until a rejection handler handles it.

## 9. What is the difference between a client and a server?

A **client** is an application or device that sends a request for data or a service. A **server** receives the request, processes it and sends a response.

Example: When we open a website:

1. The browser acts as the client.
2. The browser sends an HTTP request to the server.
3. The server processes the request.
4. The server sends an HTTP response.
5. The browser displays the result.

```text
Client (Browser)  ---- Request ---->  Server
Client (Browser)  <--- Response ----  Server
```

A client can be a browser or mobile app. A server can be a computer or program that provides data or services.

## 10. What is an API?

API stands for **Application Programming Interface**.

An API is a way for two software applications to communicate. It defines how one application can request data or functionality from another.

Example: A weather application can call a weather API to get the current temperature.

```javascript
fetch("https://example.com/api/users")
  .then((response) => response.json())
  .then((users) => console.log(users))
  .catch((error) => console.log(error));
```

The application sends a request to an API endpoint and receives data in the response.

## 11. Difference between `Promise.all()` and `Promise.allSettled()`

Both methods run multiple promises concurrently, but they handle failures differently.

**`Promise.all()`**

- Resolves when all promises fulfil.
- Rejects as soon as one promise rejects.
- If all fulfil, returns an array of values in the original input order.
- It does not automatically cancel the other operations when one rejects.

```javascript
const results = await Promise.all([
  fetchUser(),
  fetchProducts(),
  fetchOrders()
]);
```

**`Promise.allSettled()`**

- Waits until every promise has settled.
- Does not reject just because one input promise rejects.
- Returns an array with each result's `status` and either `value` or `reason`.

```javascript
const results = await Promise.allSettled([
  fetchUser(),
  fetchProducts(),
  fetchOrders()
]);

console.log(results);
```

Example result:

```javascript
[
  { status: "fulfilled", value: user },
  { status: "rejected", reason: error },
  { status: "fulfilled", value: orders }
]
```

| `Promise.all()` | `Promise.allSettled()` |
|---|---|
| Rejects if an input promise rejects | Waits for every promise to settle |
| Useful when every operation must succeed | Useful when we need every operation's outcome |
| Returns values if all succeed | Returns status objects for all inputs |

## 12. When do we use dot notation (`.`) and square brackets (`[]`) for object properties?

Both are used to access object properties.

**Dot notation:** Use it when the property name is known and is a valid JavaScript identifier.

```javascript
const student = { name: "Kiran", age: 22 };
console.log(student.name);
```

**Square bracket notation:** Use it when the property name is stored in a variable, contains spaces or special characters, or needs to be calculated.

```javascript
const student = {
  name: "Kiran",
  age: 22,
  "home city": "Bengaluru"
};

const key = "name";

console.log(student[key]);         // Kiran
console.log(student["home city"]); // Bengaluru
```

Important difference:

```javascript
student.key;  // Looks for a property literally named "key"
student[key]; // Uses the value stored in the key variable
```

## 13. What is Content-Type in an HTTP response?

`Content-Type` is an HTTP header that tells the client what type of data the response body contains.

Examples:

```http
Content-Type: application/json
Content-Type: text/html
Content-Type: text/plain
Content-Type: text/css
Content-Type: image/png
```

Example response:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"name": "Kiran", "age": 22}
```

The `Content-Type` header describes the format of the response body. It is different from the HTTP status code, which describes the result of the request.

## 14. Explain some CSS background properties

CSS background properties control the background of an element.

**`background-color`** – Sets the background colour.

```css
body {
  background-color: lightblue;
}
```

**`background-image`** – Sets an image as the background.

```css
.hero {
  background-image: url("background.jpg");
}
```

**`background-repeat`** – Controls whether the image repeats.

```css
.hero {
  background-repeat: no-repeat;
}
```

Common values: `repeat`, `no-repeat`, `repeat-x`, `repeat-y`.

**`background-size`** – Controls the size of the image.

```css
.hero {
  background-size: cover;
}
```

- `cover`: Fills the element; some parts of the image may be cropped.
- `contain`: Shows the complete image; empty space may remain.

**`background-position`** – Controls where the image appears.

```css
.hero {
  background-position: center;
}
```

Other values include `top`, `bottom`, `left`, `right`, and custom positions.

**`background-attachment`** – Controls whether the background scrolls with the page or stays fixed relative to the viewport.

```css
body {
  background-attachment: fixed;
}
```

**Shorthand `background`:** We can combine multiple background properties.

```css
.hero {
  background: lightblue url("background.jpg") no-repeat center / cover;
}
```

## 15. Difference between `json.load()` and `json.dump()` in Python

Both functions belong to Python's built-in `json` module.

- `json.load()` reads JSON data from a file and converts it into a Python object.
- `json.dump()` converts a Python object into JSON format and writes it to a file.

**`json.load()`**

```python
import json

with open("data.json", "r") as file:
    data = json.load(file)

print(data)
```

**`json.dump()`**

```python
import json

data = {
    "name": "Kiran",
    "age": 22
}

with open("data.json", "w") as file:
    json.dump(data, file, indent=4)
```

| Function | Purpose |
|---|---|
| `json.load(file)` | JSON file → Python object |
| `json.dump(data, file)` | Python object → JSON file |
| `json.loads(string)` | JSON string → Python object |
| `json.dumps(data)` | Python object → JSON string |

**Remember:** `load` and `dump` work with file objects. `loads` and `dumps` work with strings.
