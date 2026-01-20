# Browser Storage Guide - Interview Preparation

## Overview
Browsers provide several mechanisms to store data on the client side. Each has different use cases, limitations, and characteristics.

---

## 1. Cookies 🍪

### What are Cookies?
Small pieces of data (max 4KB) stored by the browser and sent with every HTTP request to the same domain.

### Characteristics
- **Size Limit**: ~4KB per cookie
- **Expiration**: Can be set with `expires` or `max-age` attribute
- **Scope**: Available across browser tabs/windows for same domain
- **Sent with**: Every HTTP request (including images, CSS, JS)
- **Access**: Both client-side (JavaScript) and server-side
- **Security**: Can be secured with `HttpOnly`, `Secure`, and `SameSite` flags

### Syntax
```javascript
// Setting a cookie
document.cookie = "username=John; expires=Thu, 18 Dec 2025 12:00:00 UTC; path=/";

// Reading cookies
console.log(document.cookie); // "username=John; theme=dark"

// Deleting a cookie (set expiration to past date)
document.cookie = "username=; expires=Thu, 01 Jan 1970 00:00:00 UTC; path=/;";
```

### Cookie Attributes
```javascript
// HttpOnly - Prevents JavaScript access (security)
Set-Cookie: sessionId=abc123; HttpOnly

// Secure - Only sent over HTTPS
Set-Cookie: token=xyz; Secure

// SameSite - CSRF protection
Set-Cookie: session=abc; SameSite=Strict  // Lax, None

// Domain & Path - Scope control
Set-Cookie: name=value; Domain=.example.com; Path=/api
```

### Use Cases
- ✅ Authentication tokens
- ✅ Session management
- ✅ User preferences (if small)
- ✅ Tracking/analytics
- ✅ Shopping cart (small data)

### Pros
- Works with server-side code
- Automatic expiration
- Sent automatically with requests

### Cons
- Small size limit (4KB)
- Sent with every request (performance overhead)
- Can be vulnerable to XSS attacks
- More complex API

---

## 2. localStorage 💾

### What is localStorage?
A key-value storage mechanism that persists data even after the browser is closed.

### Characteristics
- **Size Limit**: ~5-10MB (varies by browser)
- **Expiration**: Never expires (until cleared)
- **Scope**: Available across all tabs/windows for same origin
- **Sent with**: Never sent automatically
- **Access**: Client-side only (JavaScript)
- **Storage Type**: String key-value pairs

### Syntax
```javascript
// Setting data
localStorage.setItem('username', 'John');
localStorage.setItem('user', JSON.stringify({ name: 'John', age: 30 }));

// Getting data
const username = localStorage.getItem('username');
const user = JSON.parse(localStorage.getItem('user'));

// Removing data
localStorage.removeItem('username');

// Clearing all data
localStorage.clear();

// Getting key by index
const key = localStorage.key(0);

// Getting number of items
const length = localStorage.length;
```

### Advanced Usage
```javascript
// Storing objects
const user = { id: 1, name: 'John' };
localStorage.setItem('user', JSON.stringify(user));
const retrieved = JSON.parse(localStorage.getItem('user'));

// Iterating through all items
for (let i = 0; i < localStorage.length; i++) {
  const key = localStorage.key(i);
  const value = localStorage.getItem(key);
  console.log(key, value);
}

// Using Object.entries
Object.entries(localStorage).forEach(([key, value]) => {
  console.log(key, value);
});
```

### Use Cases
- ✅ User preferences/settings
- ✅ Caching API responses
- ✅ Offline data storage
- ✅ Form data persistence
- ✅ Theme preferences
- ✅ Shopping cart (larger data)

### Pros
- Large storage capacity (5-10MB)
- Simple API
- Persists after browser close
- Not sent with requests (better performance)
- Synchronous API

### Cons
- Only stores strings (need JSON.stringify/parse)
- Client-side only
- No expiration mechanism
- Can be cleared by user
- Synchronous (can block main thread)

### Events
```javascript
// Listen for storage changes (in other tabs/windows)
window.addEventListener('storage', (e) => {
  console.log('Key changed:', e.key);
  console.log('Old value:', e.oldValue);
  console.log('New value:', e.newValue);
  console.log('Storage area:', e.storageArea);
});
```

---

## 3. sessionStorage 📝

### What is sessionStorage?
Similar to localStorage, but data is cleared when the browser tab/window is closed.

### Characteristics
- **Size Limit**: ~5-10MB (varies by browser)
- **Expiration**: When tab/window closes
- **Scope**: Only available in the same tab/window
- **Sent with**: Never sent automatically
- **Access**: Client-side only (JavaScript)
- **Storage Type**: String key-value pairs

### Syntax
```javascript
// Same API as localStorage
sessionStorage.setItem('tempData', 'value');
const data = sessionStorage.getItem('tempData');
sessionStorage.removeItem('tempData');
sessionStorage.clear();
```

### Use Cases
- ✅ Form data (temporary)
- ✅ Multi-step form state
- ✅ Temporary user input
- ✅ Tab-specific data
- ✅ One-time operations

### Pros
- Large storage capacity
- Simple API
- Tab-specific (privacy)
- Not sent with requests
- Automatic cleanup

### Cons
- Only stores strings
- Client-side only
- Lost when tab closes
- Synchronous API

---

## 4. IndexedDB 🗄️

### What is IndexedDB?
A low-level API for storing large amounts of structured data (including files/blobs).

### Characteristics
- **Size Limit**: ~50% of disk space (or browser limit)
- **Expiration**: Never (until cleared)
- **Scope**: Same origin
- **Storage Type**: Structured data, objects, files
- **Access**: Asynchronous API

### Use Cases
- ✅ Large datasets
- ✅ Offline applications
- ✅ File storage
- ✅ Complex queries
- ✅ Indexed searches

### Basic Example
```javascript
// Opening database
const request = indexedDB.open('MyDatabase', 1);

request.onupgradeneeded = (event) => {
  const db = event.target.result;
  const objectStore = db.createObjectStore('users', { keyPath: 'id' });
  objectStore.createIndex('name', 'name', { unique: false });
};

request.onsuccess = (event) => {
  const db = event.target.result;
  // Use database
};

request.onerror = (event) => {
  console.error('Database error:', event.target.error);
};
```

---

## Comparison Table

| Feature | Cookies | localStorage | sessionStorage | IndexedDB |
|---------|---------|--------------|----------------|-----------|
| **Size Limit** | ~4KB | ~5-10MB | ~5-10MB | ~50% disk |
| **Expiration** | Manual | Never | Tab close | Never |
| **Scope** | Domain | Origin | Tab | Origin |
| **Sent with Requests** | Yes | No | No | No |
| **Server Access** | Yes | No | No | No |
| **API Type** | String | String | String | Async/Object |
| **Use Case** | Auth, small data | Persist data | Temp data | Large/complex |

---

## Common Interview Questions

### Q1: What's the difference between localStorage and sessionStorage?
**Answer**: localStorage persists data even after browser closes, while sessionStorage clears data when the tab/window closes. localStorage is shared across tabs, sessionStorage is tab-specific.

### Q2: How do you store objects in localStorage?
**Answer**: Use `JSON.stringify()` when storing and `JSON.parse()` when retrieving:
```javascript
localStorage.setItem('user', JSON.stringify({ name: 'John' }));
const user = JSON.parse(localStorage.getItem('user'));
```

### Q3: What happens if localStorage is full?
**Answer**: Browser throws a `QuotaExceededError`. You should handle this:
```javascript
try {
  localStorage.setItem('key', 'value');
} catch (e) {
  if (e.name === 'QuotaExceededError') {
    console.error('Storage quota exceeded');
  }
}
```

### Q4: Are localStorage operations synchronous or asynchronous?
**Answer**: Synchronous - they block the main thread. For large operations, consider IndexedDB or Web Workers.

### Q5: How do you share data between tabs using localStorage?
**Answer**: Use the `storage` event listener:
```javascript
window.addEventListener('storage', (e) => {
  if (e.key === 'sharedData') {
    console.log('Data updated:', e.newValue);
  }
});
```

### Q6: What are cookie security flags?
**Answer**: 
- `HttpOnly`: Prevents JavaScript access (prevents XSS)
- `Secure`: Only sent over HTTPS
- `SameSite`: CSRF protection (Strict/Lax/None)

### Q7: When would you use cookies vs localStorage?
**Answer**: 
- **Cookies**: When server needs access (auth tokens), small data (<4KB), needs expiration
- **localStorage**: Large data, client-only, no expiration needed, better performance

### Q8: How do you clear all browser storage?
**Answer**: 
```javascript
// Cookies
document.cookie.split(";").forEach(c => {
  document.cookie = c.replace(/^ +/, "").replace(/=.*/, "=;expires=" + new Date().toUTCString() + ";path=/");
});

// localStorage
localStorage.clear();

// sessionStorage
sessionStorage.clear();
```

---

## Best Practices

1. **Always handle errors** when using storage APIs
2. **Use try-catch** for localStorage/sessionStorage operations
3. **Validate data** before storing (size, format)
4. **Don't store sensitive data** in localStorage (XSS vulnerability)
5. **Use JSON.stringify/parse** for objects
6. **Set appropriate cookie flags** (HttpOnly, Secure, SameSite)
7. **Clean up** unused storage data
8. **Consider privacy** - inform users about storage usage

---

## Code Examples

### Cookie Helper Functions
```javascript
// Set cookie
function setCookie(name, value, days) {
  const expires = new Date();
  expires.setTime(expires.getTime() + days * 24 * 60 * 60 * 1000);
  document.cookie = `${name}=${value};expires=${expires.toUTCString()};path=/`;
}

// Get cookie
function getCookie(name) {
  const nameEQ = name + "=";
  const ca = document.cookie.split(';');
  for (let i = 0; i < ca.length; i++) {
    let c = ca[i];
    while (c.charAt(0) === ' ') c = c.substring(1, c.length);
    if (c.indexOf(nameEQ) === 0) return c.substring(nameEQ.length, c.length);
  }
  return null;
}

// Delete cookie
function deleteCookie(name) {
  document.cookie = `${name}=;expires=Thu, 01 Jan 1970 00:00:00 UTC;path=/;`;
}
```

### localStorage Helper with Error Handling
```javascript
const storage = {
  set: (key, value) => {
    try {
      localStorage.setItem(key, JSON.stringify(value));
      return true;
    } catch (e) {
      console.error('Storage error:', e);
      return false;
    }
  },
  
  get: (key) => {
    try {
      const item = localStorage.getItem(key);
      return item ? JSON.parse(item) : null;
    } catch (e) {
      console.error('Storage error:', e);
      return null;
    }
  },
  
  remove: (key) => {
    try {
      localStorage.removeItem(key);
      return true;
    } catch (e) {
      return false;
    }
  },
  
  clear: () => {
    try {
      localStorage.clear();
      return true;
    } catch (e) {
      return false;
    }
  }
};

// Usage
storage.set('user', { name: 'John' });
const user = storage.get('user');
```

---

## Security Considerations

1. **XSS Attacks**: localStorage can be accessed by malicious scripts
2. **CSRF**: Use SameSite cookie attribute
3. **Sensitive Data**: Never store passwords, tokens in localStorage
4. **HTTPS**: Always use Secure flag for cookies in production
5. **Sanitization**: Validate and sanitize stored data

---

Good luck with your interview! 🚀
