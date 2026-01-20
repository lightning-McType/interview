# JavaScript Interview Questions - Comprehensive Guide

## Table of Contents
1. [Fundamentals](#fundamentals)
2. [Functions & Scope](#functions--scope)
3. [Objects & Arrays](#objects--arrays)
4. [Async JavaScript](#async-javascript)
5. [Closures](#closures)
6. [`this` Binding](#this-binding)
7. [Prototypes & Inheritance](#prototypes--inheritance)
8. [ES6+ Features](#es6-features)
9. [Error Handling](#error-handling)
10. [Performance & Optimization](#performance--optimization)

---

## Fundamentals

### Q1: What are the data types in JavaScript?
**Answer**: 
- **Primitives**: `string`, `number`, `boolean`, `null`, `undefined`, `symbol`, `bigint`
- **Objects**: `object`, `array`, `function`, `date`, `regexp`

```javascript
typeof 'hello'        // 'string'
typeof 42            // 'number'
typeof true          // 'boolean'
typeof null          // 'object' (bug!)
typeof undefined     // 'undefined'
typeof Symbol()      // 'symbol'
typeof 123n          // 'bigint'
typeof {}            // 'object'
typeof []            // 'object'
typeof function(){}  // 'function'
```

### Q2: What is the difference between `null` and `undefined`?
**Answer**:
- `undefined`: Variable declared but not assigned, missing parameter, missing property
- `null`: Explicitly assigned empty value, intentional absence

```javascript
let a;           // undefined
let b = null;    // null
let c = {};      // object
c.prop;          // undefined
```

### Q3: What is type coercion?
**Answer**: Automatic conversion between types.

```javascript
'5' + 3        // '53' (string concatenation)
'5' - 3        // 2 (number subtraction)
'5' * '2'      // 10 (number multiplication)
true + 1       // 2
false + 1      // 1
'5' == 5       // true (loose equality)
'5' === 5      // false (strict equality)
```

### Q4: Explain `==` vs `===`
**Answer**:
- `==`: Loose equality (type coercion)
- `===`: Strict equality (no coercion, compares type and value)

```javascript
5 == '5'      // true
5 === '5'     // false
null == undefined  // true
null === undefined // false
```

### Q5: What is hoisting?
**Answer**: JavaScript moves declarations to top of scope.

```javascript
console.log(x);     // undefined (not error!)
var x = 5;

// Equivalent to:
var x;
console.log(x);
x = 5;

// let/const are hoisted but in TDZ (Temporal Dead Zone)
console.log(y);     // ReferenceError
let y = 5;
```

---

## Functions & Scope

### Q6: What is the difference between function declaration and expression?
**Answer**:

```javascript
// Declaration (hoisted)
function add(a, b) {
  return a + b;
}

// Expression (not hoisted)
const add = function(a, b) {
  return a + b;
};

// Arrow function
const add = (a, b) => a + b;
```

### Q7: What is scope in JavaScript?
**Answer**: Where variables are accessible.

```javascript
// Global scope
var global = 'global';

function outer() {
  // Function scope
  var outerVar = 'outer';
  
  function inner() {
    // Inner function scope
    var innerVar = 'inner';
    console.log(global);    // 'global'
    console.log(outerVar);  // 'outer'
    console.log(innerVar);  // 'inner'
  }
  
  inner();
}
```

### Q8: What is the difference between `var`, `let`, and `const`?
**Answer**:

| Feature | `var` | `let` | `const` |
|---------|-------|-------|---------|
| **Scope** | Function | Block | Block |
| **Hoisting** | Yes (undefined) | Yes (TDZ) | Yes (TDZ) |
| **Reassignment** | Yes | Yes | No |
| **Redeclaration** | Yes | No | No |

```javascript
// var
function test() {
  if (true) {
    var x = 1;
  }
  console.log(x); // 1 (function scoped)
}

// let/const
function test() {
  if (true) {
    let y = 1;
    const z = 1;
  }
  console.log(y); // ReferenceError (block scoped)
  console.log(z); // ReferenceError
}
```

### Q9: What are arrow functions?
**Answer**: Shorter syntax, lexical `this`, no `arguments`.

```javascript
// Regular function
function add(a, b) {
  return a + b;
}

// Arrow function
const add = (a, b) => a + b;

// Differences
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

### Q10: What are default parameters?
**Answer**: Default values for function parameters.

```javascript
function greet(name = 'Guest', greeting = 'Hello') {
  return `${greeting}, ${name}!`;
}

greet();              // 'Hello, Guest!'
greet('John');        // 'Hello, John!'
greet('John', 'Hi');  // 'Hi, John!'
```

---

## Objects & Arrays

### Q11: What is the difference between shallow and deep copy?
**Answer**:

```javascript
// Shallow copy
const obj = { a: 1, b: { c: 2 } };
const shallow = Object.assign({}, obj);
const shallow2 = { ...obj };

shallow.b.c = 3;
console.log(obj.b.c); // 3 (mutated!)

// Deep copy
const deep = JSON.parse(JSON.stringify(obj));
deep.b.c = 4;
console.log(obj.b.c); // 3 (not mutated)

// Or use structuredClone (modern)
const deep2 = structuredClone(obj);
```

### Q12: Explain array methods: map, filter, reduce
**Answer**:

```javascript
const numbers = [1, 2, 3, 4, 5];

// map - transform each element
const doubled = numbers.map(n => n * 2);
// [2, 4, 6, 8, 10]

// filter - select elements
const evens = numbers.filter(n => n % 2 === 0);
// [2, 4]

// reduce - accumulate to single value
const sum = numbers.reduce((acc, n) => acc + n, 0);
// 15

// Chaining
const result = numbers
  .filter(n => n % 2 === 0)
  .map(n => n * 2)
  .reduce((acc, n) => acc + n, 0);
// 12
```

### Q13: What is the spread operator?
**Answer**: Expands iterables.

```javascript
// Arrays
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const combined = [...arr1, ...arr2]; // [1, 2, 3, 4, 5, 6]

// Objects
const obj1 = { a: 1, b: 2 };
const obj2 = { c: 3, ...obj1 }; // { c: 3, a: 1, b: 2 }

// Function arguments
Math.max(...[1, 2, 3]); // 3
```

### Q14: What is destructuring?
**Answer**: Extract values from arrays/objects.

```javascript
// Array destructuring
const [a, b, c] = [1, 2, 3];
const [first, ...rest] = [1, 2, 3, 4];

// Object destructuring
const { name, age } = { name: 'John', age: 30 };
const { name: userName, age: userAge } = { name: 'John', age: 30 };

// Default values
const { name = 'Guest' } = {};

// Nested
const { user: { name } } = { user: { name: 'John' } };
```

### Q15: What are Set and Map?
**Answer**:

```javascript
// Set - unique values
const set = new Set([1, 2, 2, 3]);
console.log(set); // Set(3) {1, 2, 3}
set.add(4);
set.has(2); // true
set.delete(2);

// Map - key-value pairs
const map = new Map();
map.set('name', 'John');
map.set('age', 30);
map.get('name'); // 'John'
map.has('age');  // true
map.delete('age');
```

---

## Async JavaScript

### Q16: What is a Promise?
**Answer**: Object representing eventual completion/failure of async operation.

```javascript
const promise = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve('Success!');
    // or reject('Error!');
  }, 1000);
});

promise
  .then(result => console.log(result))
  .catch(error => console.error(error))
  .finally(() => console.log('Done'));
```

### Q17: What is async/await?
**Answer**: Syntactic sugar for Promises.

```javascript
// Promise
function fetchData() {
  return fetch('/api/data')
    .then(res => res.json())
    .then(data => console.log(data))
    .catch(err => console.error(err));
}

// async/await
async function fetchData() {
  try {
    const res = await fetch('/api/data');
    const data = await res.json();
    console.log(data);
  } catch (err) {
    console.error(err);
  }
}
```

### Q18: What is the difference between Promise.all and Promise.allSettled?
**Answer**:

```javascript
const p1 = Promise.resolve(1);
const p2 = Promise.reject('Error');
const p3 = Promise.resolve(3);

// Promise.all - fails fast
Promise.all([p1, p2, p3])
  .then(console.log)  // Never executes
  .catch(console.error); // 'Error'

// Promise.allSettled - waits for all
Promise.allSettled([p1, p2, p3])
  .then(results => {
    // [{status: 'fulfilled', value: 1},
    //  {status: 'rejected', reason: 'Error'},
    //  {status: 'fulfilled', value: 3}]
  });
```

### Q19: Explain the event loop
**Answer**: See `javascript-runtime-guide.md` for detailed explanation.

```javascript
console.log('1');
setTimeout(() => console.log('2'), 0);
Promise.resolve().then(() => console.log('3'));
console.log('4');
// Output: 1, 4, 3, 2
```

### Q20: What is a callback hell?
**Answer**: Nested callbacks making code hard to read.

```javascript
// Callback hell
getData(function(a) {
  getMoreData(a, function(b) {
    getMoreData(b, function(c) {
      // Deep nesting
    });
  });
});

// Solution: Promises/async-await
const a = await getData();
const b = await getMoreData(a);
const c = await getMoreData(b);
```

---

## Closures

### Q21: What is a closure?
**Answer**: Function that has access to outer scope even after outer returns.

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

### Q22: Common closure use cases
**Answer**:

```javascript
// 1. Data privacy
function createCounter() {
  let count = 0;
  return {
    increment: () => ++count,
    decrement: () => --count,
    getCount: () => count
  };
}

// 2. Function factories
function multiplyBy(multiplier) {
  return function(number) {
    return number * multiplier;
  };
}

const double = multiplyBy(2);
double(5); // 10

// 3. Event handlers
function setupButton(buttonId, message) {
  document.getElementById(buttonId).onclick = function() {
    alert(message); // Closure over message
  };
}
```

---

## `this` Binding

### Q23: What is `this` in JavaScript?
**Answer**: Context object, depends on how function is called.

```javascript
// Default binding
function foo() {
  console.log(this); // window (strict: undefined)
}

// Implicit binding
const obj = {
  name: 'John',
  greet() {
    console.log(this.name); // 'John'
  }
};

// Explicit binding
function greet() {
  console.log(this.name);
}
greet.call({ name: 'John' }); // 'John'
greet.apply({ name: 'John' }); // 'John'
const bound = greet.bind({ name: 'John' });
bound(); // 'John'

// Arrow functions (lexical this)
const obj = {
  name: 'John',
  regular: function() {
    console.log(this.name); // 'John'
  },
  arrow: () => {
    console.log(this.name); // undefined
  }
};
```

---

## Prototypes & Inheritance

### Q24: What is prototypal inheritance?
**Answer**: Objects inherit from other objects via prototype chain.

```javascript
// Constructor function
function Person(name) {
  this.name = name;
}

Person.prototype.greet = function() {
  return `Hello, I'm ${this.name}`;
};

const john = new Person('John');
john.greet(); // "Hello, I'm John"

// ES6 Classes
class Person {
  constructor(name) {
    this.name = name;
  }
  
  greet() {
    return `Hello, I'm ${this.name}`;
  }
}

class Developer extends Person {
  constructor(name, language) {
    super(name);
    this.language = language;
  }
  
  code() {
    return `${this.name} codes in ${this.language}`;
  }
}
```

### Q25: What is the difference between `__proto__` and `prototype`?
**Answer**:

```javascript
function Person() {}
const john = new Person();

// prototype - property of constructor function
Person.prototype.greet = function() {};

// __proto__ - property of instance (points to prototype)
console.log(john.__proto__ === Person.prototype); // true

// Modern way
Object.getPrototypeOf(john) === Person.prototype; // true
```

---

## ES6+ Features

### Q26: What are template literals?
**Answer**: String interpolation with backticks.

```javascript
const name = 'John';
const age = 30;

// Old way
const str = 'Hello, ' + name + ', age ' + age;

// Template literal
const str = `Hello, ${name}, age ${age}`;

// Multi-line
const html = `
  <div>
    <h1>${name}</h1>
  </div>
`;
```

### Q27: What are generators?
**Answer**: Functions that can be paused and resumed.

```javascript
function* numberGenerator() {
  yield 1;
  yield 2;
  yield 3;
}

const gen = numberGenerator();
console.log(gen.next()); // { value: 1, done: false }
console.log(gen.next()); // { value: 2, done: false }
console.log(gen.next()); // { value: 3, done: false }
console.log(gen.next()); // { value: undefined, done: true }
```

### Q28: What are Symbols?
**Answer**: Unique, immutable primitive values.

```javascript
const sym1 = Symbol('description');
const sym2 = Symbol('description');
console.log(sym1 === sym2); // false (always unique)

// Use cases
const PRIVATE_KEY = Symbol('private');
const obj = {
  [PRIVATE_KEY]: 'secret'
};
```

### Q29: What is optional chaining?
**Answer**: Safe property access.

```javascript
const user = {
  name: 'John',
  address: {
    city: 'NYC'
  }
};

// Old way
const city = user && user.address && user.address.city;

// Optional chaining
const city = user?.address?.city;

// Also works for methods
user?.getName?.();
```

### Q30: What is nullish coalescing?
**Answer**: Default value operator.

```javascript
// || returns first truthy value
const value1 = null || 'default';     // 'default'
const value2 = 0 || 'default';        // 'default' (problem!)

// ?? returns first non-nullish value
const value3 = null ?? 'default';     // 'default'
const value4 = 0 ?? 'default';         // 0 (correct!)
const value5 = undefined ?? 'default'; // 'default'
```

---

## Error Handling

### Q31: How do you handle errors?
**Answer**:

```javascript
// try-catch
try {
  riskyOperation();
} catch (error) {
  console.error('Error:', error.message);
} finally {
  cleanup();
}

// Promise catch
promise
  .then(result => {})
  .catch(error => console.error(error));

// async/await
try {
  const result = await asyncOperation();
} catch (error) {
  console.error(error);
}
```

### Q32: What is the difference between throw and return?
**Answer**:

```javascript
// throw - stops execution, goes to catch
function divide(a, b) {
  if (b === 0) {
    throw new Error('Division by zero');
  }
  return a / b;
}

// return - exits function normally
function getValue() {
  return 42;
}
```

---

## Performance & Optimization

### Q33: What is debouncing and throttling?
**Answer**:

```javascript
// Debounce - execute after delay
function debounce(func, delay) {
  let timeoutId;
  return function(...args) {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => func.apply(this, args), delay);
  };
}

// Throttle - execute at most once per interval
function throttle(func, limit) {
  let inThrottle;
  return function(...args) {
    if (!inThrottle) {
      func.apply(this, args);
      inThrottle = true;
      setTimeout(() => inThrottle = false, limit);
    }
  };
}
```

### Q34: What is memoization?
**Answer**: Caching function results.

```javascript
function memoize(fn) {
  const cache = {};
  return function(...args) {
    const key = JSON.stringify(args);
    if (cache[key]) {
      return cache[key];
    }
    const result = fn.apply(this, args);
    cache[key] = result;
    return result;
  };
}

const fibonacci = memoize(function(n) {
  if (n < 2) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);
});
```

### Q35: How do you prevent memory leaks?
**Answer**:

```javascript
// 1. Remove event listeners
element.addEventListener('click', handler);
element.removeEventListener('click', handler);

// 2. Clear timers
const id = setInterval(() => {}, 1000);
clearInterval(id);

// 3. Avoid global variables
// Bad
window.data = largeArray;

// Good
const data = largeArray;

// 4. Clean up closures
function outer() {
  const largeData = new Array(1000000);
  return function inner() {
    // Holds reference to largeData
  };
}
```

---

## Advanced Topics

### Q36: What is currying?
**Answer**: Transforming function to take arguments one at a time.

```javascript
// Regular function
function add(a, b, c) {
  return a + b + c;
}

// Curried function
function curriedAdd(a) {
  return function(b) {
    return function(c) {
      return a + b + c;
    };
  };
}

curriedAdd(1)(2)(3); // 6

// Arrow function version
const curriedAdd = a => b => c => a + b + c;
```

### Q37: What is the difference between `Object.freeze` and `Object.seal`?
**Answer**:

```javascript
const obj = { a: 1, b: 2 };

// Object.seal - can modify, can't add/delete
Object.seal(obj);
obj.a = 3;        // OK
obj.c = 4;        // Ignored
delete obj.b;     // Ignored

// Object.freeze - can't modify/add/delete
Object.freeze(obj);
obj.a = 3;        // Ignored
obj.c = 4;        // Ignored
delete obj.b;     // Ignored
```

### Q38: What is the difference between `forEach` and `map`?
**Answer**:

```javascript
const arr = [1, 2, 3];

// forEach - executes function, returns undefined
arr.forEach(x => console.log(x)); // 1, 2, 3
const result1 = arr.forEach(x => x * 2); // undefined

// map - transforms array, returns new array
const result2 = arr.map(x => x * 2); // [2, 4, 6]
```

### Q39: Explain `bind`, `call`, and `apply`
**Answer**:

```javascript
function greet(greeting, punctuation) {
  return `${greeting}, ${this.name}${punctuation}`;
}

const person = { name: 'John' };

// call - arguments as comma-separated
greet.call(person, 'Hello', '!'); // 'Hello, John!'

// apply - arguments as array
greet.apply(person, ['Hi', '?']); // 'Hi, John?'

// bind - returns new function
const bound = greet.bind(person, 'Hey');
bound('!'); // 'Hey, John!'
```

### Q40: What is the difference between `slice` and `splice`?
**Answer**:

```javascript
const arr = [1, 2, 3, 4, 5];

// slice - returns new array, doesn't mutate
const sliced = arr.slice(1, 3); // [2, 3]
console.log(arr); // [1, 2, 3, 4, 5] (unchanged)

// splice - modifies array, returns removed elements
const spliced = arr.splice(1, 2); // [2, 3]
console.log(arr); // [1, 4, 5] (mutated)
```

---

## Quick Reference

### Truthy/Falsy Values
```javascript
// Falsy: false, 0, '', null, undefined, NaN
// Truthy: everything else
```

### Type Checking
```javascript
Array.isArray([])           // true
typeof [] === 'object'      // true (careful!)
Object.prototype.toString.call([]) // '[object Array]'
```

### Common Patterns
```javascript
// Default value
const value = obj?.prop ?? 'default';

// Conditional property
const obj = {
  ...(condition && { prop: value })
};

// Array to object
const obj = array.reduce((acc, item) => {
  acc[item.id] = item;
  return acc;
}, {});
```

---

Good luck with your interview! 🚀
