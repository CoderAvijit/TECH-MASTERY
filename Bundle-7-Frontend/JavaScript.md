# JavaScript

---

## 1. JavaScript Fundamentals

### 📖 Definition
JavaScript is a high-level, interpreted, dynamically-typed programming language that enables interactive behavior in web browsers and server-side development via Node.js. It's the only language natively supported by browsers for executing logic.

### 💡 Why it exists
HTML defines structure, CSS defines style, but neither handles interactivity. JavaScript enables: DOM manipulation (show/hide elements), event handling (respond to clicks), API calls (fetch data without page reload), form validation, and complex single-page applications.

### 🌍 Real-world analogy
If HTML is the building structure and CSS is the interior design, JavaScript is the electrical system — it makes lights turn on when you flip a switch (event listener), opens doors automatically (DOM manipulation), and calls the elevator when you press the button (API call).

### 🔍 Deep explanation
**JavaScript execution model:**
- **Single-threaded** — one call stack, one thing at a time
- **Event loop** — mechanism that allows async operations without blocking
- **Microtask queue** — `Promise` callbacks, `queueMicrotask()` — processed before next event loop tick
- **Macrotask queue** — `setTimeout`, `setInterval`, I/O callbacks — one per event loop tick
- **Call stack** — LIFO stack of function execution contexts

**Event loop order:**
1. Execute synchronous code (empty call stack)
2. Process ALL microtasks (Promise callbacks)
3. Process ONE macrotask (setTimeout callback)
4. Process microtasks again (if any created by macrotask)
5. Render (browser)
6. Repeat

**Hoisting:**
- `var` declarations hoisted to top of function scope (value = `undefined`)
- `function` declarations fully hoisted (can be called before declaration)
- `let`/`const` are in "temporal dead zone" — hoisted but not initialized (ReferenceError if accessed before declaration)

**Scope:**
- `var`: function scope (no block scope)
- `let`/`const`: block scope (respected by `if`, `for`, `{}`)
- Closure: inner function retains access to outer function's scope after outer function returns

### ❌ Bad code
```javascript
// var in loops — all callbacks share same variable
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);  // logs 3, 3, 3 (not 0, 1, 2)
}

// Callback hell
getData(function(a) {
  getMoreData(a, function(b) {
    getEvenMore(b, function(c) {
      // impossible to maintain
    });
  });
});

// == instead of ===
"5" == 5   // true (type coercion)
null == undefined  // true
```

### ✅ Good code
```javascript
// let in loops — block scope per iteration
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);  // logs 0, 1, 2
}

// async/await
async function fetchOrderData() {
  const order = await getOrder();
  const customer = await getCustomer(order.customerId);
  const products = await getProducts(order.items);
  return { order, customer, products };
}

// === strict equality
"5" === 5   // false
null === undefined  // false
```

### 💻 Complete working code

**Modern JavaScript essentials**
```javascript
// ════════════════════════════════════
// Destructuring
// ════════════════════════════════════

const order = { id: '123', status: 'pending', total: 2999, customer: { name: 'Alice', email: 'alice@example.com' } };

// Object destructuring with rename + default
const { id: orderId, status, customer: { name: customerName }, shipping = 'standard' } = order;

// Array destructuring
const [first, second, ...rest] = [1, 2, 3, 4, 5];

// Function parameter destructuring
function processOrder({ id, status, customer: { email } }) {
  console.log(`Processing order ${id} for ${email}`);
}

// ════════════════════════════════════
// Spread & Rest
// ════════════════════════════════════

// Spread — expand iterable
const updatedOrder = { ...order, status: 'confirmed', updatedAt: new Date() };
const combinedArray = [...activeOrders, ...pendingOrders];

// Rest — collect remaining
function log(level, ...messages) {
  console.log(`[${level}]`, ...messages);
}

// ════════════════════════════════════
// Optional Chaining & Nullish Coalescing
// ════════════════════════════════════

const city = customer?.address?.city ?? 'Unknown';
const count = order?.items?.length ?? 0;
customer?.notifyShipment?.();  // method call — safe if method doesn't exist

// ════════════════════════════════════
// Closures
// ════════════════════════════════════

function createCounter(initial = 0) {
  let count = initial;
  return {
    increment: () => ++count,
    decrement: () => --count,
    value: () => count,
    reset: () => { count = initial; }
  };
}

const counter = createCounter(10);
counter.increment(); // 11
counter.value();    // 11
// count variable is private — encapsulation via closure

// ════════════════════════════════════
// Promises & Async/Await
// ════════════════════════════════════

// Promise creation
function fetchOrder(id) {
  return new Promise((resolve, reject) => {
    fetch(`/api/orders/${id}`)
      .then(response => {
        if (!response.ok) reject(new Error(`HTTP ${response.status}`));
        return response.json();
      })
      .then(resolve)
      .catch(reject);
  });
}

// Parallel execution
async function loadDashboard(userId) {
  const [orders, notifications, profile] = await Promise.all([
    fetchOrders(userId),
    fetchNotifications(userId),
    fetchProfile(userId)
  ]);
  return { orders, notifications, profile };
}

// Sequential with early exit
async function processPayment(orderId) {
  try {
    const order = await orderService.findById(orderId);
    if (order.status !== 'pending') throw new Error('Order not in pending state');

    const result = await paymentService.charge(order.totalCents, order.paymentMethod);
    await orderService.confirm(orderId, result.transactionId);

    return { success: true, transactionId: result.transactionId };
  } catch (error) {
    await orderService.markFailed(orderId, error.message);
    throw error;
  }
}

// Promise.allSettled — continue even if some fail
async function notifyAll(userIds) {
  const results = await Promise.allSettled(
    userIds.map(id => notifyUser(id))
  );
  const failures = results.filter(r => r.status === 'rejected');
  if (failures.length > 0) {
    console.warn(`${failures.length} notifications failed`);
  }
}

// Promise.race — timeout pattern
function withTimeout(promise, ms) {
  const timeout = new Promise((_, reject) =>
    setTimeout(() => reject(new Error(`Timeout after ${ms}ms`)), ms));
  return Promise.race([promise, timeout]);
}

// ════════════════════════════════════
// Array Methods
// ════════════════════════════════════

const orders = [
  { id: 1, status: 'pending', total: 100 },
  { id: 2, status: 'delivered', total: 250 },
  { id: 3, status: 'pending', total: 175 },
  { id: 4, status: 'cancelled', total: 80 }
];

// Filter + map + reduce chain
const pendingRevenue = orders
  .filter(o => o.status === 'pending')
  .map(o => o.total)
  .reduce((sum, total) => sum + total, 0);  // 275

// find vs filter
const order = orders.find(o => o.id === 2);  // first match or undefined
const pending = orders.filter(o => o.status === 'pending');  // all matches

// some / every
const hasUrgent = orders.some(o => o.total > 200);        // true
const allDelivered = orders.every(o => o.status === 'delivered');  // false

// sort (careful — mutates array, use spread to avoid)
const sorted = [...orders].sort((a, b) => b.total - a.total);  // descending

// flatMap
const allItems = orders.flatMap(o => o.items ?? []);  // flatten nested arrays

// Object.entries for map operations
const orderMap = Object.fromEntries(
  orders.map(o => [o.id, o])
);  // { 1: order1, 2: order2, ... }

// GroupBy (modern)
const grouped = Object.groupBy(orders, o => o.status);
// { pending: [...], delivered: [...], cancelled: [...] }

// ════════════════════════════════════
// Classes & Modules
// ════════════════════════════════════

// Modern class with private fields
class Order {
  #id;          // private field
  #status;
  #items = [];

  constructor(id) {
    this.#id = id;
    this.#status = 'pending';
  }

  get id() { return this.#id; }
  get status() { return this.#status; }
  get total() { return this.#items.reduce((sum, item) => sum + item.total, 0); }

  addItem(item) {
    if (this.#status !== 'pending') throw new Error('Cannot modify non-pending order');
    this.#items.push(item);
    return this;  // fluent interface
  }

  confirm() {
    if (this.#items.length === 0) throw new Error('Cannot confirm empty order');
    this.#status = 'confirmed';
    return this;
  }

  toJSON() {
    return { id: this.#id, status: this.#status, items: this.#items, total: this.total };
  }
}

// Module pattern (ES Modules)
// orders.js
export class OrderService {
  async getAll(filters) { /* ... */ }
  async getById(id) { /* ... */ }
  async create(data) { /* ... */ }
}

export const ORDER_STATUSES = ['pending', 'confirmed', 'shipped', 'delivered', 'cancelled'];

// Import in another module
import { OrderService, ORDER_STATUSES } from './orders.js';
import OrderService as Orders from './orders.js';  // rename

// ════════════════════════════════════
// Error Handling
// ════════════════════════════════════

// Custom errors
class ApiError extends Error {
  constructor(message, statusCode, details) {
    super(message);
    this.name = 'ApiError';
    this.statusCode = statusCode;
    this.details = details;
  }
}

class ValidationError extends ApiError {
  constructor(fields) {
    super('Validation failed', 400, fields);
    this.name = 'ValidationError';
  }
}

// Error handling in async functions
async function safeFetch(url) {
  try {
    const response = await fetch(url);
    if (!response.ok) {
      throw new ApiError(`HTTP error`, response.status);
    }
    return await response.json();
  } catch (error) {
    if (error instanceof ApiError) throw error;
    // Network error
    throw new ApiError('Network error — please check your connection', 0);
  }
}

// ════════════════════════════════════
// DOM Manipulation
// ════════════════════════════════════

// Event delegation — one listener for many elements
document.getElementById('orders-table').addEventListener('click', (event) => {
  const button = event.target.closest('[data-action]');
  if (!button) return;

  const action = button.dataset.action;
  const orderId = button.closest('tr').dataset.orderId;

  switch (action) {
    case 'view':   viewOrder(orderId); break;
    case 'cancel': cancelOrder(orderId); break;
    case 'ship':   shipOrder(orderId); break;
  }
});

// Efficient DOM updates — build fragment, append once
function renderOrderList(orders) {
  const fragment = document.createDocumentFragment();
  for (const order of orders) {
    const row = createOrderRow(order);
    fragment.appendChild(row);
  }
  document.getElementById('orders-tbody').replaceChildren(fragment);
}

// Debounce — limit function calls during rapid events
function debounce(fn, delay) {
  let timeoutId;
  return function(...args) {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => fn.apply(this, args), delay);
  };
}

const handleSearch = debounce(async (query) => {
  const orders = await orderService.search(query);
  renderOrderList(orders);
}, 300);

document.getElementById('search').addEventListener('input', (e) => handleSearch(e.target.value));

// Throttle — execute at most once per interval
function throttle(fn, interval) {
  let lastCall = 0;
  return function(...args) {
    const now = Date.now();
    if (now - lastCall >= interval) {
      lastCall = now;
      return fn.apply(this, args);
    }
  };
}

window.addEventListener('scroll', throttle(updateScrollPosition, 100));
```

### ⚠️ Common mistakes
- **Mutating function parameters** — modifying object/array arguments mutates caller's data; return new copies
- **Forgetting `async`/`await`** — calling async function without `await` returns a Promise, not the value
- **Unhandled Promise rejection** — always `.catch()` or `try/catch` in async functions
- **Memory leaks from event listeners** — adding listeners without removal (especially in components that mount/unmount)
- **`this` context loss** — `const fn = obj.method; fn()` — `this` is undefined in strict mode; use arrow functions or `.bind()`

### 🔄 Version evolution
| Version | Key Features |
|---------|-------------|
| ES5 (2009) | `strict mode`, `JSON`, `Array.forEach/map/filter` |
| ES6/2015 | `let`/`const`, arrow functions, classes, modules, Promise, template literals, destructuring |
| ES2017 | `async`/`await`, `Object.entries/values` |
| ES2020 | Optional chaining `?.`, nullish coalescing `??`, `Promise.allSettled`, BigInt |
| ES2021 | `Promise.any`, `??=`, `||=`, `&&=`, `String.replaceAll` |
| ES2022 | Top-level `await`, class private fields `#`, `Array.at()` |
| ES2023 | `Array.findLast`, `toSorted`, `toReversed`, `toSpliced` (non-mutating) |
| ES2024 | `Promise.withResolvers`, `Object.groupBy` |

### 🎯 Best practices
- Always use `const` by default; use `let` only when reassignment is needed; never use `var`
- Use `===` (strict equality) everywhere; never `==`
- Handle all Promise rejections — unhandled rejections crash Node.js, cause silent failures in browsers
- Use `structuredClone()` for deep cloning (ES2022), spread `{...obj}` for shallow clone
- Prefer immutable operations: `toSorted`, `toReversed`, `toSpliced` over mutating `sort`, `reverse`, `splice`

### ❓ Interview Q&A
**Q: Explain the JavaScript event loop and why it matters.**
A: JavaScript is single-threaded — only one piece of code runs at a time. The event loop enables asynchronous behavior: when an async operation (setTimeout, fetch) completes, its callback is queued in either the microtask queue (Promises) or macrotask queue (setTimeout). The event loop continuously checks: if the call stack is empty, process all microtasks, then process one macrotask, then repeat. This means Promise callbacks always run before setTimeout callbacks, and synchronous code always completes before any callbacks. Understanding this prevents bugs like "why is my Promise resolved value undefined" (forgot await) or "why does setTimeout(fn, 0) run after Promise.resolve().then(fn)."

**Q: What is the difference between `null` and `undefined`?**
A: `undefined` means a variable has been declared but not assigned a value, or a function parameter wasn't provided, or an object property doesn't exist. `null` is an explicit assignment meaning "intentionally no value." `typeof undefined === 'undefined'`; `typeof null === 'object'` (a historic bug in JavaScript). Use `null` when you want to explicitly clear a value; `undefined` is the default "absence" state. Use `?? ` (nullish coalescing) to handle both: `value ?? defaultValue` returns `defaultValue` if `value` is `null` or `undefined`.
