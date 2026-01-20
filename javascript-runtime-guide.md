# JavaScript Runtime Environment Guide - Interview Preparation

## Overview
Understanding JavaScript's runtime environment is crucial for writing efficient code and debugging. This guide covers the event loop, call stack, heap, and how JavaScript executes code.

---

## JavaScript Engine Components

### 1. Call Stack
LIFO (Last In, First Out) data structure that tracks function calls.

```javascript
function first() {
  console.log('First');
  second();
}

function second() {
  console.log('Second');
  third();
}

function third() {
  console.log('Third');
}

first();
// Call stack: [first, second, third]
// Output: First, Second, Third
```

### 2. Heap
Unstructured memory pool where objects are stored.

```javascript
// Objects allocated in heap
const obj = { name: 'John' };
const arr = [1, 2, 3];
```

### 3. Web APIs (Browser)
APIs provided by the browser (not part of JavaScript engine):
- `setTimeout`, `setInterval`
- `fetch`, `XMLHttpRequest`
- DOM APIs (`document`, `window`)
- `addEventListener`

### 4. Callback Queue (Task Queue)
Queue that holds callbacks waiting to be executed.

### 5. Microtask Queue
Higher priority queue for promises and other microtasks.

---

## Event Loop

The event loop is JavaScript's concurrency model. It continuously checks:
1. Is call stack empty?
2. Are there tasks in callback queue?
3. Move task to call stack and execute

### Visual Flow

```
┌─────────────────┐
│   Call Stack    │ ← Synchronous code executes here
└─────────────────┘
         ↑
         │
    ┌────┴────┐
    │ Event   │ ← Checks if stack is empty
    │  Loop   │
    └────┬────┘
         │
    ┌────┴─────────────────┐
    │                       │
┌───┴────┐          ┌───────┴──────┐
│ Web    │          │  Callback    │
│ APIs   │ ────────→│    Queue     │
└────────┘          └──────────────┘
```

---

## Execution Order: Call Stack → Microtasks → Macrotasks

### Priority Order
1. **Call Stack** (synchronous code)
2. **Microtask Queue** (Promises, queueMicrotask, MutationObserver)
3. **Macrotask Queue** (setTimeout, setInterval, I/O)

```javascript
console.log('1');

setTimeout(() => console.log('2'), 0);

Promise.resolve().then(() => console.log('3'));

console.log('4');

// Output: 1, 4, 3, 2
// Explanation:
// 1. '1' - synchronous
// 2. setTimeout queued (macrotask)
// 3. Promise queued (microtask)
// 4. '4' - synchronous
// 5. Call stack empty, process microtasks → '3'
// 6. Process macrotasks → '2'
```

---

## Detailed Examples

### Example 1: Basic Event Loop

```javascript
console.log('Start');

setTimeout(() => {
  console.log('Timeout');
}, 0);

console.log('End');

// Output:
// Start
// End
// Timeout
```

**Explanation:**
1. `console.log('Start')` → Call stack → Executes
2. `setTimeout` → Web API → Callback queued
3. `console.log('End')` → Call stack → Executes
4. Call stack empty → Event loop → Moves callback to stack
5. `console.log('Timeout')` → Executes

### Example 2: Microtasks vs Macrotasks

```javascript
console.log('1');

setTimeout(() => console.log('2'), 0);

Promise.resolve().then(() => {
  console.log('3');
  setTimeout(() => console.log('4'), 0);
});

Promise.resolve().then(() => console.log('5'));

console.log('6');

// Output: 1, 6, 3, 5, 2, 4
```

**Step-by-step:**
1. `'1'` - synchronous
2. `setTimeout('2')` - macrotask queue
3. `Promise('3')` - microtask queue
4. `Promise('5')` - microtask queue
5. `'6'` - synchronous
6. **Call stack empty** → Process microtasks
   - Execute `'3'` → `setTimeout('4')` added to macrotask queue
   - Execute `'5'`
7. Process macrotasks → `'2'`, then `'4'`

### Example 3: Nested Promises

```javascript
Promise.resolve().then(() => {
  console.log('Promise 1');
  Promise.resolve().then(() => {
    console.log('Promise 2');
  });
});

console.log('Sync');

// Output: Sync, Promise 1, Promise 2
```

**Key Point:** Microtasks are processed completely before moving to macrotasks.

### Example 4: Blocking the Event Loop

```javascript
console.log('Start');

setTimeout(() => console.log('Timeout'), 0);

// Blocking operation
let start = Date.now();
while (Date.now() - start < 3000) {
  // Block for 3 seconds
}

console.log('End');

// Output after 3 seconds:
// Start
// End
// Timeout
```

**Explanation:** Synchronous code blocks the event loop, delaying async callbacks.

---

## Call Stack Deep Dive

### Stack Overflow

```javascript
function recursive() {
  recursive(); // Infinite recursion
}

recursive();
// Error: Maximum call stack size exceeded
```

### Stack Trace

```javascript
function a() {
  b();
}

function b() {
  c();
}

function c() {
  throw new Error('Error occurred');
}

a();
// Error: Error occurred
//   at c (file.js:8)
//   at b (file.js:4)
//   at a (file.js:1)
```

---

## Memory Management

### Stack vs Heap

```javascript
// Stack: Primitive values
let num = 42;
let str = 'hello';

// Heap: Objects (references stored in stack)
let obj = { name: 'John' };
let arr = [1, 2, 3];
```

### Garbage Collection

JavaScript uses automatic garbage collection (mark-and-sweep algorithm).

```javascript
let obj = { data: 'large' };
obj = null; // Object becomes eligible for garbage collection
```

---

## Common Interview Questions

### Q1: What is the event loop?
**Answer**: Mechanism that allows JavaScript to handle asynchronous operations. It continuously checks if the call stack is empty, then moves callbacks from queues to the call stack.

### Q2: What is the difference between microtasks and macrotasks?
**Answer**:
- **Microtasks**: Higher priority (Promises, queueMicrotask). Processed completely before macrotasks.
- **Macrotasks**: Lower priority (setTimeout, setInterval, I/O). Processed after all microtasks.

### Q3: What is the call stack?
**Answer**: LIFO data structure tracking function calls. When a function is called, it's pushed; when it returns, it's popped.

### Q4: Explain the execution order of this code:
```javascript
console.log('1');
setTimeout(() => console.log('2'), 0);
Promise.resolve().then(() => console.log('3'));
console.log('4');
```
**Answer**: `1, 4, 3, 2`
- Synchronous: `1`, `4`
- Microtasks: `3` (Promise)
- Macrotasks: `2` (setTimeout)

### Q5: What happens when you call setTimeout with 0 delay?
**Answer**: Callback is queued as a macrotask, not executed immediately. It waits for:
1. Call stack to be empty
2. All microtasks to complete

### Q6: Can JavaScript be truly multithreaded?
**Answer**: JavaScript is single-threaded, but Web Workers allow parallel execution in separate threads. Main thread handles UI, workers handle heavy computations.

### Q7: What is a stack overflow?
**Answer**: Error when call stack exceeds maximum size, usually from infinite recursion or deep recursion.

### Q8: How does JavaScript handle blocking operations?
**Answer**: Synchronous blocking operations freeze the UI. Use async operations (Promises, async/await) or Web Workers for heavy computations.

### Q9: What is the difference between setTimeout and setImmediate (Node.js)?
**Answer**:
- `setTimeout`: Executes after minimum delay (may be longer)
- `setImmediate`: Executes on next iteration of event loop (more predictable)

### Q10: Explain this code execution:
```javascript
async function async1() {
  console.log('1');
  await async2();
  console.log('2');
}

async function async2() {
  console.log('3');
}

console.log('4');
async1();
console.log('5');
```
**Answer**: `4, 1, 3, 5, 2`
- `'4'` - synchronous
- `async1()` starts → `'1'` - synchronous
- `await async2()` → `'3'` - synchronous
- `'5'` - synchronous (async1 paused)
- `'2'` - microtask (after await resolves)

---

## Advanced Concepts

### Web Workers

```javascript
// main.js
const worker = new Worker('worker.js');
worker.postMessage('Hello');
worker.onmessage = (e) => {
  console.log('From worker:', e.data);
};

// worker.js
self.onmessage = (e) => {
  console.log('From main:', e.data);
  self.postMessage('World');
};
```

### requestAnimationFrame

```javascript
function animate() {
  // Animation code
  requestAnimationFrame(animate);
}
animate();
```

**Priority**: Higher than setTimeout, synced with browser repaint.

### queueMicrotask

```javascript
console.log('1');
queueMicrotask(() => console.log('2'));
console.log('3');
// Output: 1, 3, 2
```

---

## Execution Context

### Global Execution Context
Created when script first runs.

### Function Execution Context
Created when function is called.

### Execution Context Components:
1. **Variable Environment**: `var`, `let`, `const` declarations
2. **Lexical Environment**: Scope chain
3. **`this` binding**: Context object

```javascript
function outer() {
  let x = 10;
  
  function inner() {
    console.log(x); // Access outer scope
  }
  
  inner();
}
```

---

## Hoisting

### Variable Hoisting

```javascript
console.log(x); // undefined (not error!)
var x = 5;

// Equivalent to:
var x;
console.log(x);
x = 5;
```

### Function Hoisting

```javascript
sayHello(); // Works!

function sayHello() {
  console.log('Hello');
}

// Function expressions are NOT hoisted
sayHi(); // Error!
const sayHi = () => console.log('Hi');
```

---

## Closures

```javascript
function outer() {
  let count = 0;
  
  return function inner() {
    count++;
    return count;
  };
}

const counter = outer();
console.log(counter()); // 1
console.log(counter()); // 2
```

**Key Point**: Inner function maintains access to outer scope even after outer returns.

---

## `this` Binding

### Default Binding
```javascript
function foo() {
  console.log(this); // window (strict: undefined)
}
foo();
```

### Implicit Binding
```javascript
const obj = {
  name: 'John',
  greet() {
    console.log(this.name); // 'John'
  }
};
obj.greet();
```

### Explicit Binding
```javascript
function greet() {
  console.log(this.name);
}

const obj = { name: 'John' };
greet.call(obj); // 'John'
greet.apply(obj); // 'John'
const bound = greet.bind(obj);
bound(); // 'John'
```

### Arrow Functions
```javascript
const obj = {
  name: 'John',
  regular: function() {
    console.log(this.name); // 'John'
  },
  arrow: () => {
    console.log(this.name); // undefined (lexical this)
  }
};
```

---

## Memory Leaks

### Common Causes

```javascript
// 1. Global variables
window.data = new Array(1000000).fill(0);

// 2. Closures holding references
function outer() {
  const largeData = new Array(1000000);
  return function() {
    // Holds reference to largeData
  };
}

// 3. Event listeners not removed
element.addEventListener('click', handler);
// element.removeEventListener('click', handler); // Missing!

// 4. Timers not cleared
const id = setInterval(() => {}, 1000);
// clearInterval(id); // Missing!
```

---

## Performance Tips

1. **Avoid blocking the event loop** - Use async operations
2. **Debounce/throttle** - Limit function calls
3. **Use Web Workers** - For heavy computations
4. **Clean up** - Remove event listeners, clear timers
5. **Avoid memory leaks** - Don't hold unnecessary references
6. **Use requestAnimationFrame** - For animations
7. **Batch DOM updates** - Reduce reflows/repaints

---

## Visual Summary

```
┌─────────────────────────────────────┐
│         JavaScript Engine           │
│  ┌──────────┐      ┌──────────┐    │
│  │   Heap   │      │   Stack  │    │
│  │ (Objects)│      │(Functions)│   │
│  └──────────┘      └──────────┘    │
└─────────────────────────────────────┘
           │
           │
┌──────────┴──────────────────────────┐
│         Browser/Node.js             │
│  ┌──────────┐      ┌──────────┐    │
│  │ Web APIs │      │  Event   │    │
│  │          │─────→│   Loop   │    │
│  └──────────┘      └──────────┘    │
│         │                │          │
│         │                │          │
│  ┌──────┴─────┐  ┌──────┴──────┐  │
│  │ Macrotask  │  │ Microtask   │  │
│  │   Queue    │  │   Queue     │  │
│  └────────────┘  └─────────────┘  │
└─────────────────────────────────────┘
```

---

Good luck with your interview! 🚀
