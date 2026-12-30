# JavaScript DOM Cheatsheet

## 1. What is DOM?

DOM stands for **Document Object Model**.

- DOM is a browser-provided programming interface.
- It represents an HTML document as a tree of objects.
- JavaScript uses DOM to access and manipulate HTML elements.
- DOM is not part of JavaScript itself; it is provided by the browser.

Example:

```html
<h1 id="heading">Hello World</h1>
<p class="description">Welcome</p>
```

Conceptual DOM tree:

```text
document
   |
   html
   |
   body
   |
   |---- h1
   |      |
   |      Hello World
   |
   |---- p
          |
          Welcome
```

---

## 2. Selecting HTML Elements

| Method | Purpose | Example |
|---|---|---|
| `getElementById()` | Select by ID | `document.getElementById("heading")` |
| `getElementsByClassName()` | Select by class | `document.getElementsByClassName("description")` |
| `getElementsByTagName()` | Select by tag | `document.getElementsByTagName("p")` |
| `querySelector()` | Select first matching CSS selector | `document.querySelector(".description")` |
| `querySelectorAll()` | Select all matching CSS selectors | `document.querySelectorAll("p")` |

### Examples

```javascript
const heading = document.getElementById("heading");

const descriptions = document.getElementsByClassName("description");

const paragraphs = document.getElementsByTagName("p");

const firstParagraph = document.querySelector("p");

const allParagraphs = document.querySelectorAll("p");
```

**Important differences:**

- `querySelector()` returns the first matching element.
- `querySelectorAll()` returns a static NodeList.
- `getElementsByClassName()` and `getElementsByTagName()` return live HTMLCollections.

---

## 3. Accessing and Modifying Content

HTML:

```html
<h1 id="heading">Hello World</h1>
```

JavaScript:

```javascript
const heading = document.getElementById("heading");
```

| Property | Purpose |
|---|---|
| `innerHTML` | Gets or sets HTML content |
| `innerText` | Gets or sets rendered text |
| `textContent` | Gets or sets text content |
| `outerHTML` | Gets or sets the element including its HTML tag |

Examples:

```javascript
heading.innerHTML = "<span>Hello</span>";

heading.innerText = "Welcome";

heading.textContent = "Hello JavaScript";
```

### Difference between innerHTML and textContent

```javascript
heading.innerHTML = "<b>Hello</b>";
```

Renders Hello in bold.

```javascript
heading.textContent = "<b>Hello</b>";
```

Displays the literal text `<b>Hello</b>`.

---

## 4. Modifying CSS

HTML:

```html
<p id="message">Hello</p>
```

JavaScript:

```javascript
const message = document.getElementById("message");
```

### Using style

```javascript
message.style.color = "red";
message.style.backgroundColor = "yellow";
message.style.fontSize = "20px";
message.style.display = "none";
```

CSS properties with hyphens are generally written in camelCase in JavaScript.

Examples:

- `background-color` → `backgroundColor`
- `font-size` → `fontSize`

### Using classList

```javascript
message.classList.add("active");

message.classList.remove("active");

message.classList.toggle("active");

message.classList.contains("active");
```

| Method | Purpose |
|---|---|
| `add()` | Adds a class |
| `remove()` | Removes a class |
| `toggle()` | Adds class if absent; removes if present |
| `contains()` | Checks whether class exists |

---

## 5. Creating and Removing HTML Elements

### createElement()

Creates a new HTML element.

```javascript
const paragraph = document.createElement("p");
```

### appendChild()

Adds an element as the last child of another element.

```javascript
const container = document.getElementById("container");

paragraph.textContent = "New paragraph";

container.appendChild(paragraph);
```

### append()

Adds nodes or text to an element.

```javascript
container.append("Hello");

container.append(paragraph);
```

### prepend()

Adds content at the beginning.

```javascript
container.prepend(paragraph);
```

### remove()

Removes an element.

```javascript
paragraph.remove();
```

### replaceWith()

Replaces an element with another node or text.

```javascript
paragraph.replaceWith(document.createElement("h2"));
```

---

## 6. Working with Attributes

HTML:

```html
<img id="profile" src="old.jpg" alt="Profile">
```

JavaScript:

```javascript
const image = document.getElementById("profile");
```

| Method | Purpose |
|---|---|
| `getAttribute()` | Gets an attribute value |
| `setAttribute()` | Sets an attribute value |
| `removeAttribute()` | Removes an attribute |
| `hasAttribute()` | Checks whether an attribute exists |

Examples:

```javascript
image.getAttribute("src");

image.setAttribute("src", "new.jpg");

image.removeAttribute("alt");

image.hasAttribute("src");
```

Common attributes can also be accessed through properties:

```javascript
image.src = "new.jpg";

image.alt = "New profile";
```

---

## 7. DOM Events

An event is an action or occurrence that the browser can detect, such as a click, key press or form submission.

### addEventListener()

Attaches an event handler to an element.

HTML:

```html
<button id="btn">Click Me</button>
```

JavaScript:

```javascript
const button = document.getElementById("btn");

button.addEventListener("click", function () {
    console.log("Button clicked");
});
```

### Common Events

| Event | When it occurs |
|---|---|
| `click` | Element is clicked |
| `dblclick` | Element is double-clicked |
| `mouseover` | Pointer moves over an element |
| `mouseout` | Pointer leaves an element |
| `keydown` | Keyboard key is pressed |
| `keyup` | Keyboard key is released |
| `input` | Input value changes |
| `change` | Form control value is committed |
| `submit` | Form is submitted |
| `load` | Resource or document finishes loading |

### removeEventListener()

Removes an event handler.

```javascript
function handleClick() {
    console.log("Clicked");
}

button.addEventListener("click", handleClick);

button.removeEventListener("click", handleClick);
```

The same function reference must be supplied when removing the listener.

---

## 8. Event Object

The browser passes an event object to the event handler.

```javascript
button.addEventListener("click", function (event) {
    console.log(event);
});
```

Useful event properties and methods:

| Property / Method | Purpose |
|---|---|
| `event.target` | Element where the event originated |
| `event.currentTarget` | Element whose handler is executing |
| `event.type` | Event type |
| `event.preventDefault()` | Prevents the default browser action |
| `event.stopPropagation()` | Stops further event propagation |

Example:

```javascript
document.querySelector("a").addEventListener("click", function (event) {
    event.preventDefault();

    console.log("Default navigation prevented");
});
```

---

## 9. Working with Forms

HTML:

```html
<form id="myForm">
    <input type="text" id="username">
    <button type="submit">Submit</button>
</form>
```

JavaScript:

```javascript
const form = document.getElementById("myForm");

const username = document.getElementById("username");

form.addEventListener("submit", function (event) {
    event.preventDefault();

    console.log(username.value);
});
```

### Useful Form Properties

| Property | Purpose |
|---|---|
| `value` | Gets or sets input value |
| `checked` | Checks whether checkbox/radio is selected |
| `disabled` | Enables or disables a form control |
| `selectedIndex` | Gets the selected option index |

---

## 10. Traversing the DOM

DOM traversal means moving between related elements in the DOM tree.

HTML:

```html
<div id="parent">
    <p id="child">Hello</p>
</div>
```

JavaScript:

```javascript
const child = document.getElementById("child");
```

| Property | Purpose |
|---|---|
| `parentElement` | Gets parent element |
| `children` | Gets child elements |
| `firstElementChild` | Gets first child element |
| `lastElementChild` | Gets last child element |
| `nextElementSibling` | Gets next sibling element |
| `previousElementSibling` | Gets previous sibling element |

Examples:

```javascript
child.parentElement;

child.parentElement.children;

child.parentElement.firstElementChild;
```

---

## 11. Document and Element Properties

| Property | Purpose |
|---|---|
| `document.title` | Gets or changes page title |
| `document.URL` | Gets current document URL |
| `document.body` | Accesses body element |
| `document.head` | Accesses head element |
| `element.id` | Gets or sets element ID |
| `element.className` | Gets or sets class attribute |
| `element.tagName` | Gets element tag name |
| `element.children` | Gets child elements |

---

## 12. DOMContentLoaded

The `DOMContentLoaded` event fires when the browser has parsed the HTML document and built the DOM tree.

```javascript
document.addEventListener("DOMContentLoaded", function () {
    const heading = document.getElementById("heading");

    console.log(heading);
});
```

This is useful when JavaScript needs to access HTML elements that might not have been parsed yet.

---

## 13. Quick Revision: Important DOM Methods

| Method | Purpose |
|---|---|
| `getElementById()` | Select element by ID |
| `querySelector()` | Select first matching element |
| `querySelectorAll()` | Select all matching elements |
| `createElement()` | Create element |
| `appendChild()` | Add child element |
| `remove()` | Remove element |
| `setAttribute()` | Set attribute |
| `getAttribute()` | Get attribute |
| `addEventListener()` | Attach event handler |
| `removeEventListener()` | Remove event handler |
| `closest()` | Find nearest matching ancestor |
| `matches()` | Check whether element matches a CSS selector |

---

## 14. Important Interview Questions

1. What is DOM?
2. Is DOM part of JavaScript?
3. What is the difference between `getElementById()` and `querySelector()`?
4. What is the difference between `querySelector()` and `querySelectorAll()`?
5. What is the difference between HTMLCollection and NodeList?
6. What is the difference between `innerHTML`, `innerText` and `textContent`?
7. What is the difference between `append()` and `appendChild()`?
8. What is `classList`?
9. What is an event listener?
10. What is the difference between `event.target` and `event.currentTarget`?
11. What does `event.preventDefault()` do?
12. What is event bubbling?
13. What is event delegation?
14. What is the purpose of `DOMContentLoaded`?
15. How do you create and remove an HTML element using JavaScript?

---

## 15. Mini Practice Examples

### Change heading text

```javascript
const heading = document.getElementById("heading");

heading.textContent = "Welcome to JavaScript";
```

### Change background colour on button click

```javascript
const button = document.getElementById("btn");

button.addEventListener("click", function () {
    document.body.style.backgroundColor = "lightblue";
});
```

### Add a new list item

```javascript
const list = document.getElementById("list");

const item = document.createElement("li");

item.textContent = "New Item";

list.appendChild(item);
```

### Remove an element

```javascript
const element = document.getElementById("remove-me");

element.remove();
```

### Toggle a CSS class

```javascript
const box = document.getElementById("box");

box.classList.toggle("active");
```

---

**End of JavaScript DOM Cheatsheet**