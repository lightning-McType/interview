# Redux Guide - Interview Preparation

## Overview
Redux is a predictable state container for JavaScript applications. It helps manage application state in a centralized, predictable way.

---

## Core Concepts

### 1. Store
Single source of truth that holds the entire application state.

```javascript
import { createStore } from 'redux';

const store = createStore(reducer);
```

### 2. Actions
Plain JavaScript objects that describe what happened.

```javascript
// Action creator
const increment = () => ({
  type: 'INCREMENT'
});

const addTodo = (text) => ({
  type: 'ADD_TODO',
  payload: { text, id: Date.now() }
});

// Action (plain object)
{
  type: 'INCREMENT'
}
```

### 3. Reducers
Pure functions that take current state and action, return new state.

```javascript
const initialState = { count: 0 };

const counterReducer = (state = initialState, action) => {
  switch (action.type) {
    case 'INCREMENT':
      return { ...state, count: state.count + 1 };
    case 'DECREMENT':
      return { ...state, count: state.count - 1 };
    case 'RESET':
      return { ...state, count: 0 };
    default:
      return state;
  }
};
```

### 4. Dispatch
Method to send actions to the store.

```javascript
store.dispatch(increment());
```

### 5. Subscribe
Method to listen to state changes.

```javascript
const unsubscribe = store.subscribe(() => {
  console.log('State changed:', store.getState());
});
```

---

## Redux Flow (Unidirectional Data Flow)

```
User Action → Dispatch Action → Reducer → New State → UI Updates
```

1. **User interacts** with UI
2. **Action dispatched** via `store.dispatch(action)`
3. **Reducer called** with current state and action
4. **New state returned** (immutable update)
5. **Store notifies** subscribers
6. **UI re-renders** with new state

---

## Complete Example

```javascript
import { createStore } from 'redux';

// Action Types (constants)
const INCREMENT = 'INCREMENT';
const DECREMENT = 'DECREMENT';
const RESET = 'RESET';

// Action Creators
const increment = () => ({ type: INCREMENT });
const decrement = () => ({ type: DECREMENT });
const reset = () => ({ type: RESET });

// Initial State
const initialState = { count: 0 };

// Reducer
const counterReducer = (state = initialState, action) => {
  switch (action.type) {
    case INCREMENT:
      return { ...state, count: state.count + 1 };
    case DECREMENT:
      return { ...state, count: state.count - 1 };
    case RESET:
      return { ...state, count: 0 };
    default:
      return state;
  }
};

// Create Store
const store = createStore(counterReducer);

// Subscribe to changes
store.subscribe(() => {
  console.log('Current state:', store.getState());
});

// Dispatch actions
store.dispatch(increment()); // { count: 1 }
store.dispatch(increment()); // { count: 2 }
store.dispatch(decrement()); // { count: 1 }
store.dispatch(reset());     // { count: 0 }
```

---

## Redux Toolkit (Modern Approach)

Redux Toolkit (RTK) is the official, opinionated way to write Redux.

### createSlice
Simplifies reducer and action creation.

```javascript
import { createSlice } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',
  initialState: { count: 0 },
  reducers: {
    increment: (state) => {
      state.count += 1; // Immer allows direct mutation
    },
    decrement: (state) => {
      state.count -= 1;
    },
    incrementByAmount: (state, action) => {
      state.count += action.payload;
    },
  },
});

export const { increment, decrement, incrementByAmount } = counterSlice.actions;
export default counterSlice.reducer;
```

### configureStore
Enhanced store setup with good defaults.

```javascript
import { configureStore } from '@reduxjs/toolkit';
import counterReducer from './counterSlice';

const store = configureStore({
  reducer: {
    counter: counterReducer,
  },
});
```

### createAsyncThunk
Handle async operations.

```javascript
import { createAsyncThunk } from '@reduxjs/toolkit';

export const fetchUser = createAsyncThunk(
  'user/fetchUser',
  async (userId) => {
    const response = await fetch(`/api/users/${userId}`);
    return response.json();
  }
);

// In reducer
const userSlice = createSlice({
  name: 'user',
  initialState: { data: null, loading: false, error: null },
  extraReducers: (builder) => {
    builder
      .addCase(fetchUser.pending, (state) => {
        state.loading = true;
      })
      .addCase(fetchUser.fulfilled, (state, action) => {
        state.loading = false;
        state.data = action.payload;
      })
      .addCase(fetchUser.rejected, (state, action) => {
        state.loading = false;
        state.error = action.error.message;
      });
  },
});
```

---

## React-Redux Integration

### Provider
Wrap app to provide store.

```javascript
import { Provider } from 'react-redux';
import store from './store';

function App() {
  return (
    <Provider store={store}>
      <Counter />
    </Provider>
  );
}
```

### useSelector
Read state from store.

```javascript
import { useSelector } from 'react-redux';

function Counter() {
  const count = useSelector((state) => state.counter.count);
  return <div>Count: {count}</div>;
}
```

### useDispatch
Dispatch actions.

```javascript
import { useDispatch } from 'react-redux';
import { increment, decrement } from './counterSlice';

function Counter() {
  const dispatch = useDispatch();
  const count = useSelector((state) => state.counter.count);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => dispatch(increment())}>+</button>
      <button onClick={() => dispatch(decrement())}>-</button>
    </div>
  );
}
```

---

## Middleware

### Redux Thunk
Handle async actions.

```javascript
import { createStore, applyMiddleware } from 'redux';
import thunk from 'redux-thunk';

const fetchUser = (userId) => {
  return async (dispatch) => {
    dispatch({ type: 'FETCH_USER_START' });
    try {
      const response = await fetch(`/api/users/${userId}`);
      const user = await response.json();
      dispatch({ type: 'FETCH_USER_SUCCESS', payload: user });
    } catch (error) {
      dispatch({ type: 'FETCH_USER_ERROR', payload: error.message });
    }
  };
};

const store = createStore(reducer, applyMiddleware(thunk));
store.dispatch(fetchUser(123));
```

### Redux Logger
Log actions and state changes.

```javascript
import logger from 'redux-logger';
const store = createStore(reducer, applyMiddleware(logger));
```

### Custom Middleware

```javascript
const loggerMiddleware = (store) => (next) => (action) => {
  console.log('Dispatching:', action);
  const result = next(action);
  console.log('New state:', store.getState());
  return result;
};
```

---

## Selectors

### Basic Selector
```javascript
const selectCount = (state) => state.counter.count;
```

### Memoized Selector (Reselect)
```javascript
import { createSelector } from '@reduxjs/toolkit';

const selectTodos = (state) => state.todos.items;
const selectFilter = (state) => state.todos.filter;

const selectFilteredTodos = createSelector(
  [selectTodos, selectFilter],
  (todos, filter) => {
    return todos.filter(todo => todo.text.includes(filter));
  }
);
```

---

## Common Patterns

### Combining Reducers
```javascript
import { combineReducers } from 'redux';

const rootReducer = combineReducers({
  counter: counterReducer,
  todos: todosReducer,
  user: userReducer,
});

const store = createStore(rootReducer);
```

### Normalized State Shape
```javascript
// Bad (nested)
{
  users: [
    { id: 1, name: 'John', posts: [{ id: 1, title: 'Post 1' }] }
  ]
}

// Good (normalized)
{
  users: {
    byId: {
      1: { id: 1, name: 'John' }
    },
    allIds: [1]
  },
  posts: {
    byId: {
      1: { id: 1, userId: 1, title: 'Post 1' }
    },
    allIds: [1]
  }
}
```

---

## Common Interview Questions

### Q1: What is Redux and why use it?
**Answer**: Redux is a predictable state container. Benefits:
- Centralized state management
- Predictable state updates (pure reducers)
- Time-travel debugging
- Easy to test
- Works well with React but framework-agnostic

### Q2: What are the three principles of Redux?
**Answer**:
1. **Single source of truth**: Entire app state in one store
2. **State is read-only**: Only way to change is dispatch action
3. **Changes made with pure functions**: Reducers are pure functions

### Q3: What is the difference between Redux and Context API?
**Answer**:
- **Redux**: External library, middleware support, DevTools, better for complex apps
- **Context API**: Built-in React, simpler, no middleware, good for simple state

### Q4: What is a reducer?
**Answer**: Pure function that takes (state, action) and returns new state. Must be:
- Pure (no side effects)
- Immutable (return new state, don't mutate)
- Deterministic (same input = same output)

### Q5: What is Redux Thunk?
**Answer**: Middleware that allows action creators to return functions instead of objects, enabling async operations.

### Q6: What is the difference between mapStateToProps and useSelector?
**Answer**:
- **mapStateToProps**: HOC pattern (connect API), more verbose
- **useSelector**: Hook pattern, cleaner, modern approach

### Q7: How do you handle side effects in Redux?
**Answer**: Using middleware like:
- Redux Thunk (functions)
- Redux Saga (generators)
- Redux Observable (RxJS)
- RTK Query (built-in async)

### Q8: What is Redux DevTools?
**Answer**: Browser extension for debugging Redux apps. Features:
- Time-travel debugging
- Action history
- State inspection
- Export/import state

### Q9: What is immutability and why is it important in Redux?
**Answer**: State should never be mutated directly. Benefits:
- Predictable updates
- Easy to detect changes
- Enables time-travel debugging
- Better performance with shallow equality checks

### Q10: What is Redux Toolkit and why use it?
**Answer**: Official Redux package that simplifies Redux usage:
- Less boilerplate
- Immer for "mutations"
- Built-in async handling
- Better TypeScript support
- Recommended approach

---

## Best Practices

1. **Use Redux Toolkit** - It's the modern standard
2. **Normalize state** - Keep it flat, avoid nesting
3. **Use selectors** - Memoize expensive computations
4. **Keep reducers pure** - No side effects
5. **Action creators** - Use them for consistency
6. **Don't put everything in Redux** - Only global state
7. **Use middleware** - For async operations
8. **TypeScript** - Better type safety
9. **Code splitting** - Split reducers by feature
10. **DevTools** - Always enable in development

---

## Redux vs Alternatives

| Feature | Redux | Context API | Zustand | MobX |
|---------|-------|-------------|---------|------|
| **Boilerplate** | High | Low | Low | Medium |
| **Learning Curve** | Steep | Easy | Easy | Medium |
| **DevTools** | Excellent | Basic | Good | Good |
| **Middleware** | Yes | No | No | Yes |
| **Performance** | Good | Can be slow | Excellent | Good |
| **Bundle Size** | Medium | Small | Small | Medium |

---

## Common Mistakes

1. **Mutating state directly**
```javascript
// ❌ Wrong
state.count = state.count + 1;

// ✅ Right
return { ...state, count: state.count + 1 };
```

2. **Putting everything in Redux**
```javascript
// ❌ Don't store local UI state
const [isOpen, setIsOpen] = useState(false); // Use local state

// ✅ Only global state
const user = useSelector(state => state.user);
```

3. **Not using action creators**
```javascript
// ❌ Inconsistent
dispatch({ type: 'INCREMENT' });

// ✅ Consistent
dispatch(increment());
```

4. **Forgetting to unsubscribe**
```javascript
// ✅ Clean up subscriptions
useEffect(() => {
  const unsubscribe = store.subscribe(() => {});
  return () => unsubscribe();
}, []);
```

---

## Redux Toolkit Query (RTK Query)

Modern data fetching solution.

```javascript
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';

const api = createApi({
  reducerPath: 'api',
  baseQuery: fetchBaseQuery({ baseUrl: '/api' }),
  endpoints: (builder) => ({
    getUsers: builder.query({
      query: () => 'users',
    }),
    getUser: builder.query({
      query: (id) => `users/${id}`,
    }),
  }),
});

export const { useGetUsersQuery, useGetUserQuery } = api;
```

---

Good luck with your interview! 🚀
