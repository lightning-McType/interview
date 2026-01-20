# Browser Storage Quick Reference Cheat Sheet

## 🍪 Cookies

```javascript
// Set
document.cookie = "name=value; expires=Thu, 18 Dec 2025 12:00:00 UTC; path=/";

// Get (all)
document.cookie; // "name1=value1; name2=value2"

// Delete
document.cookie = "name=; expires=Thu, 01 Jan 1970 00:00:00 UTC; path=/;";
```

**Key Points:**
- Max 4KB
- Sent with every request
- Server accessible
- Can expire

---

## 💾 localStorage

```javascript
// Set
localStorage.setItem('key', 'value');
localStorage.setItem('obj', JSON.stringify({name: 'John'}));

// Get
const value = localStorage.getItem('key');
const obj = JSON.parse(localStorage.getItem('obj'));

// Delete
localStorage.removeItem('key');

// Clear all
localStorage.clear();

// Get all keys
for (let i = 0; i < localStorage.length; i++) {
  const key = localStorage.key(i);
  console.log(key, localStorage.getItem(key));
}
```

**Key Points:**
- ~5-10MB limit
- Persists after browser close
- Client-side only
- Never expires

---

## 📝 sessionStorage

```javascript
// Same API as localStorage
sessionStorage.setItem('key', 'value');
const value = sessionStorage.getItem('key');
sessionStorage.removeItem('key');
sessionStorage.clear();
```

**Key Points:**
- ~5-10MB limit
- Cleared when tab closes
- Tab-specific
- Client-side only

---

## 🔄 Cross-Tab Communication

```javascript
// Listen for storage changes in other tabs
window.addEventListener('storage', (e) => {
  console.log('Changed:', e.key, e.newValue);
});
```

---

## ⚠️ Error Handling

```javascript
try {
  localStorage.setItem('key', 'value');
} catch (e) {
  if (e.name === 'QuotaExceededError') {
    console.error('Storage full!');
  }
}
```

---

## 📊 Quick Comparison

| | Cookies | localStorage | sessionStorage |
|---|---|---|---|
| **Size** | 4KB | 5-10MB | 5-10MB |
| **Expires** | Manual | Never | Tab close |
| **Sent with requests** | ✅ | ❌ | ❌ |
| **Server access** | ✅ | ❌ | ❌ |
| **Cross-tab** | ✅ | ✅ | ❌ |

---

## 🎯 When to Use What?

- **Cookies**: Auth tokens, small data server needs
- **localStorage**: User preferences, cached data, offline storage
- **sessionStorage**: Form data, temporary state, tab-specific data

---

## 🔒 Security Best Practices

1. Never store passwords in any storage
2. Use `HttpOnly` flag for sensitive cookies
3. Use `Secure` flag for cookies in production
4. Validate and sanitize stored data
5. Be aware of XSS vulnerabilities with localStorage
