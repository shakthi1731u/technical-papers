# Asynchronous JavaScript – Complete Cheatsheet

## 1. Synchronous JavaScript

JavaScript normally executes statements one at a time. The next statement waits for the current one to finish. This is synchronous execution.

```javascript
console.log("First");
console.log("Second");
console.log("Third");
```

Output: `First`, `Second`, `Third`.

A long-running synchronous operation blocks the main thread. In a browser, this can make the page unresponsive.

## 2. What Is Asynchronous JavaScript?

Asynchronous JavaScript lets us start an operation that takes time and continue running other code while that operation is waiting.

Common examples:
- Fetching data from an API
- Reading files in Node.js
- Waiting for a timer
- Handling browser events

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Timer finished");
}, 2000);

console.log("End");
```

Output:
```text
Start
End
Timer finished
```

JavaScript does not wait for the timer before printing `End`.

**Important:** Async does not mean every line runs at the same time. JavaScript usually runs your JavaScript code on one main thread. The environment handles or schedules waiting operations, and the event loop decides when callbacks can run.

## 3. How JavaScript Handles Async Operations

These parts work together:

### Call Stack

The call stack keeps track of functions that are currently running.

```javascript
function first() {
    second();
    console.log("First");
}

function second() {
    console.log("Second");
}

first();
```

Output:
```text
Second
First
```

`second()` is called from `first()`, so it runs and finishes before `first()` continues.

### Browser APIs and Node.js APIs

The environment provides APIs for timers, network requests, browser events and file operations. For example, `setTimeout()` schedules a callback without making JavaScript wait.

### Task Queue (Callback Queue)

When a timer or event callback is ready, it waits in a queue until JavaScript can run it.

### Microtask Queue

Promise callbacks (`then`, `catch`, `finally`) and `queueMicrotask()` use the microtask queue.

### Event Loop

The event loop coordinates when queued callbacks can run. In simplified terms:

1. Current synchronous JavaScript runs on the call stack.
2. Async work is handled or scheduled by the environment.
3. Ready callbacks wait in queues.
4. After the current stack is empty, microtasks are processed.
5. Then the event loop can take the next task, such as a timer callback.

## 4. Event Loop Example

```javascript
console.log("One");

setTimeout(() => {
    console.log("Two");
}, 0);

Promise.resolve().then(() => {
    console.log("Three");
});

console.log("Four");
```

Output:
```text
One
Four
Three
Two
```

Why?

1. `One` runs.
2. The timer callback is scheduled.
3. The Promise callback is put in the microtask queue.
4. `Four` runs; synchronous code is finished.
5. The Promise microtask runs.
6. The timer callback runs.

A `0` millisecond timer does not run immediately. It must wait for the call stack and microtasks.

## 5. Callback Functions

A callback is a function passed as an argument to another function. The receiving function calls it when needed.

A callback can be synchronous or asynchronous.

```javascript
function greet(name, callback) {
    console.log(`Hello ${name}`);
    callback();
}

function sayWelcome() {
    console.log("Welcome");
}

greet("Sam", sayWelcome);
```

Output:
```text
Hello Sam
Welcome
```

Callback used asynchronously:

```javascript
function getData(callback) {
    setTimeout(() => {
        callback("Data received");
    }, 1000);
}

getData((result) => {
    console.log(result);
});
```

## 6. Callback Hell

Callback hell happens when async callbacks are nested many levels deep. It becomes difficult to read, maintain and handle errors.

```javascript
getUser(userId, (user) => {
    getOrders(user.id, (orders) => {
        getPayment(orders[0].id, (payment) => {
            sendReceipt(payment, () => {
                console.log("Receipt sent");
            });
        });
    });
});
```

Promises and `async`/`await` help avoid this deep nesting.

## 7. Promises

A Promise is an object that represents the future result of an operation. It can finish successfully or fail.

Promise states:

1. **Pending** – still waiting.
2. **Fulfilled** – completed successfully.
3. **Rejected** – failed.

Once fulfilled or rejected, a Promise is settled and cannot change state.

### Creating a Promise

```javascript
const myPromise = new Promise((resolve, reject) => {
    const success = true;

    if (success) {
        resolve("Operation completed");
    } else {
        reject(new Error("Something went wrong"));
    }
});
```

- `resolve()` fulfills the Promise.
- `reject()` rejects the Promise.
- The executor function passed to `new Promise()` runs immediately.

### `then()`

Runs when the Promise is fulfilled.

```javascript
myPromise.then((result) => {
    console.log(result);
});
```

### `catch()`

Handles a rejected Promise.

```javascript
myPromise
    .then((result) => console.log(result))
    .catch((error) => console.log(error.message));
```

### `finally()`

Runs after the Promise settles, whether fulfilled or rejected. Useful for cleanup.

```javascript
myPromise
    .then((result) => console.log(result))
    .catch((error) => console.log(error.message))
    .finally(() => console.log("Promise finished"));
```

## 8. Promise Chaining

Each `then()` returns a new Promise. Return a value to pass it to the next `then()`.

```javascript
Promise.resolve(10)
    .then((number) => {
        console.log(number); // 10
        return number * 2;
    })
    .then((result) => {
        console.log(result); // 20
        return result + 5;
    })
    .then((finalResult) => {
        console.log(finalResult); // 25
    });
```

If a `then()` returns another Promise, the next `then()` waits for it to settle.

```javascript
function getNumber() {
    return new Promise((resolve) => {
        setTimeout(() => resolve(100), 1000);
    });
}

getNumber()
    .then(number => number * 2)
    .then(result => console.log(result)); // 200
```

If an error is thrown in a `then()`, or a Promise rejects, the next rejection handler (`catch`) handles it.

```javascript
Promise.resolve(10)
    .then((number) => {
        throw new Error("Something failed");
    })
    .catch((error) => {
        console.log(error.message);
    });
```

## 9. `async`

`async` before a function makes that function always return a Promise. A normal returned value becomes the fulfilled value of that Promise.

```javascript
async function getMessage() {
    return "Hello";
}

getMessage().then(message => console.log(message));
```

This is similar to:

```javascript
function getMessage() {
    return Promise.resolve("Hello");
}
```

## 10. `await`

`await` is used inside an `async` function, or at the top level of supported JavaScript modules. It waits for a Promise to settle and gives the fulfilled value. If the Promise rejects, `await` throws the rejection reason.

```javascript
function getData() {
    return new Promise((resolve) => {
        setTimeout(() => resolve("Data received"), 2000);
    });
}

async function showData() {
    console.log("Before request");

    const result = await getData();

    console.log(result);
    console.log("After request");
}

showData();
```

`await` pauses the current async function, not the whole JavaScript main thread. Other code can continue running.

### `then()` compared with `async`/`await`

```javascript
getData().then(result => console.log(result));
```

```javascript
async function showData() {
    const result = await getData();
    console.log(result);
}

showData();
```

Both handle a Promise. `async`/`await` often makes the flow easier to read.

## 11. Error Handling with `async`/`await`

Use `try...catch` to handle rejected Promises.

```javascript
function getData() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            reject(new Error("Unable to get data"));
        }, 1000);
    });
}

async function showData() {
    try {
        const result = await getData();
        console.log(result);
    } catch (error) {
        console.log(error.message);
    } finally {
        console.log("Request finished");
    }
}

showData();
```

## 12. Fetching Data from an API

`fetch()` sends a network request and returns a Promise.

```javascript
async function getUsers() {
    try {
        const response = await fetch(
            "https://jsonplaceholder.typicode.com/users"
        );

        if (!response.ok) {
            throw new Error(`HTTP error: ${response.status}`);
        }

        const users = await response.json();
        console.log(users);
    } catch (error) {
        console.error("Failed to get users:", error.message);
    }
}

getUsers();
```

What happens?

1. `fetch()` sends the request and returns a Promise.
2. `await` waits for the response.
3. `response.ok` checks whether the HTTP status is successful.
4. `response.json()` reads and parses the response body. It also returns a Promise.
5. `await` waits for the parsed data.
6. `catch` handles network errors, parsing errors and the error we throw for an unsuccessful HTTP status.

**Important:** `fetch()` does not reject just because the server returns 404 or 500. Check `response.ok` or `response.status`.

## 13. Sequential Async Operations

Use sequential `await` when the next operation needs the previous result.

```javascript
function getUser() {
    return new Promise(resolve => {
        setTimeout(() => resolve({ id: 1, name: "Sam" }), 1000);
    });
}

function getOrders(userId) {
    return new Promise(resolve => {
        setTimeout(() => resolve(["Order 1", "Order 2"]), 1000);
    });
}

async function showUserOrders() {
    const user = await getUser();
    console.log(user);

    const orders = await getOrders(user.id);
    console.log(orders);
}

showUserOrders();
```

The orders request starts after the user request because it needs `user.id`.

## 14. Running Independent Operations Together

If operations do not depend on each other, start them together with `Promise.all()`.

```javascript
function getUser() {
    return new Promise(resolve => {
        setTimeout(() => resolve("User data"), 2000);
    });
}

function getProducts() {
    return new Promise(resolve => {
        setTimeout(() => resolve("Product data"), 2000);
    });
}

async function getPageData() {
    const [user, products] = await Promise.all([
        getUser(),
        getProducts()
    ]);

    console.log(user);
    console.log(products);
}

getPageData();
```

Both operations start before `Promise.all()` waits for their results. This can take about as long as the slower operation, instead of adding both wait times.

Use sequential `await` when one operation depends on another. Use `Promise.all()` for independent operations.

## 15. Promise Utility Methods

### `Promise.all()`

Waits for all Promises to fulfill. Results keep the same order as the input. If one rejects, the returned Promise rejects. Other operations are not automatically cancelled.

```javascript
Promise.all([
    Promise.resolve("One"),
    Promise.resolve("Two")
]).then(results => console.log(results));
// ["One", "Two"]
```

### `Promise.allSettled()`

Waits for every Promise to settle, whether fulfilled or rejected.

```javascript
const tasks = [
    Promise.resolve("Success"),
    Promise.reject(new Error("Failed"))
];

Promise.allSettled(tasks).then(results => console.log(results));
```

Each result has a `status` and either a `value` or a `reason`.

### `Promise.race()`

Settles with the first input Promise that settles, whether fulfilled or rejected.

```javascript
const first = new Promise(resolve => {
    setTimeout(() => resolve("First finished"), 1000);
});

const second = new Promise(resolve => {
    setTimeout(() => resolve("Second finished"), 2000);
});

Promise.race([first, second]).then(console.log);
// First finished
```

### `Promise.any()`

Fulfills with the first fulfilled result. It ignores rejections unless all input Promises reject.

```javascript
const tasks = [
    Promise.reject("Failed"),
    new Promise(resolve => setTimeout(() => resolve("Worked"), 1000)),
    Promise.resolve("Already worked")
];

Promise.any(tasks).then(console.log);
// Already worked
```

If all reject, it rejects with an `AggregateError`.

### Quick comparison

| Method | Waits for | If one rejects |
|---|---|---|
| `Promise.all()` | All to fulfill | Returned Promise rejects |
| `Promise.allSettled()` | All to settle | Keeps every result |
| `Promise.race()` | First to settle | Uses first result |
| `Promise.any()` | First to fulfill | Rejects only if all reject |

## 16. `setTimeout()` and `setInterval()`

### `setTimeout()`

Schedules a callback to run once after at least the specified delay.

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Runs later");
}, 2000);

console.log("End");
```

### `setInterval()`

Schedules a callback to repeat.

```javascript
let count = 0;

const timerId = setInterval(() => {
    count++;
    console.log(count);

    if (count === 3) {
        clearInterval(timerId);
    }
}, 1000);
```

### Cancelling timers

- `clearTimeout(id)` cancels a scheduled timeout.
- `clearInterval(id)` stops a repeating interval.

```javascript
const timerId = setTimeout(() => {
    console.log("This will not run");
}, 3000);

clearTimeout(timerId);
```

The delay is not an exact execution time. A busy call stack can make the callback run later.

## 17. Common Async Mistakes

### Forgetting `await`

```javascript
async function getUser() {
    return { name: "Sam" };
}

async function showUser() {
    const user = getUser();
    console.log(user); // Promise, not the user object
}
```

Correct:

```javascript
async function showUser() {
    const user = await getUser();
    console.log(user); // { name: "Sam" }
}
```

### Not returning a Promise in a chain

```javascript
getUser()
    .then(user => {
        getOrders(user.id); // The chain does not wait for this
    })
    .then(orders => console.log(orders));
```

Correct:

```javascript
getUser()
    .then(user => {
        return getOrders(user.id);
    })
    .then(orders => console.log(orders));
```

### Using `forEach()` with `async`

`forEach()` does not wait for async callbacks to finish.

```javascript
const ids = [1, 2, 3];

ids.forEach(async id => {
    const result = await getUser(id);
    console.log(result);
});

console.log("Finished"); // May print before the requests finish
```

Use `for...of` to wait one by one:

```javascript
async function getAllUsers() {
    for (const id of ids) {
        const result = await getUser(id);
        console.log(result);
    }

    console.log("Finished");
}
```

Use `Promise.all()` to start independent operations together:

```javascript
async function getAllUsers() {
    const results = await Promise.all(
        ids.map(id => getUser(id))
    );

    console.log(results);
}
```

### Not handling errors

A rejected Promise from `fetch()` or another async function should be handled using `try...catch` or `.catch()`.

## 18. Async, Concurrency and Parallelism

- **Synchronous:** the current operation finishes before the next statement runs.
- **Asynchronous:** an operation can finish later while other code continues.
- **Concurrency:** multiple operations make progress during overlapping periods.
- **Parallelism:** multiple operations literally run at the same time, often on different CPU cores or workers.

JavaScript runs one piece of JavaScript at a time on its main thread. The environment can handle waiting work, and workers can be used for parallel execution.

## 19. Quick Revision

- JavaScript runs synchronous code on the call stack.
- Long-running synchronous code blocks the main thread.
- Async operations let other code continue while waiting.
- A callback is a function passed to another function.
- A Promise represents a future success or failure.
- Promise states: pending, fulfilled and rejected.
- `then()` handles fulfillment; `catch()` handles rejection; `finally()` runs after settlement.
- An `async` function always returns a Promise.
- `await` waits for a Promise inside the current async function; it does not block the main thread.
- Use `try...catch` to handle errors with `await`.
- Use `Promise.all()` for independent operations.
- Use sequential `await` when one operation needs another operation's result.
- Promise callbacks run as microtasks; timer callbacks run as tasks.
- A `setTimeout(..., 0)` callback does not run before synchronous code and pending microtasks.

## 20. Practice Questions

Predict the output before running each example.

### Question 1: Synchronous order

```javascript
console.log("A");
console.log("B");
console.log("C");
```

### Question 2: Timer order

```javascript
console.log("A");

setTimeout(() => {
    console.log("B");
}, 0);

console.log("C");
```

### Question 3: Promise and timer order

```javascript
console.log("A");

setTimeout(() => console.log("B"), 0);

Promise.resolve().then(() => console.log("C"));

console.log("D");
```

### Question 4: Promise chaining

```javascript
Promise.resolve(5)
    .then(number => number * 2)
    .then(number => number + 10)
    .then(result => console.log(result));
```

### Question 5: `async` and `await`

```javascript
async function show() {
    console.log("A");
    await Promise.resolve();
    console.log("B");
}

console.log("C");
show();
console.log("D");
```

### Question 6: Sequential vs together

Write two versions that call `getUser()` and `getProducts()`:
1. Run one after another.
2. Run together using `Promise.all()`.

### Question 7: Error handling

Create a Promise that rejects with an Error. Handle it using both `.catch()` and `try...catch`.
