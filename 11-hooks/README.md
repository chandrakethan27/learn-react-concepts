# 11 — Hooks (useRef, useMemo, useCallback, useReducer)

## What are Hooks?

Hooks are special functions that let functional components "hook into" React features like state and lifecycle. You've already used `useState` and `useEffect`. This topic covers the remaining built-in hooks.

**Rules of Hooks:**
1. Only call hooks at the **top level** of a function — never inside loops, conditions, or nested functions
2. Only call hooks inside **React functional components** or custom hooks

---

## `useRef`

`useRef` returns a mutable ref object whose `.current` property persists across renders without causing re-renders.

### Use Case 1: Accessing DOM elements

```jsx
import { useRef } from 'react';

function FocusInput() {
  const inputRef = useRef(null);

  function handleClick() {
    inputRef.current.focus(); // directly access the DOM element
  }

  return (
    <div>
      <input ref={inputRef} type="text" placeholder="I'll be focused" />
      <button onClick={handleClick}>Focus Input</button>
    </div>
  );
}
```

### Use Case 2: Storing mutable values (without re-rendering)

```jsx
function Timer() {
  const [running, setRunning] = useState(false);
  const intervalRef = useRef(null);

  function start() {
    setRunning(true);
    intervalRef.current = setInterval(() => {
      console.log('tick');
    }, 1000);
  }

  function stop() {
    setRunning(false);
    clearInterval(intervalRef.current);
  }

  return (
    <>
      <button onClick={start} disabled={running}>Start</button>
      <button onClick={stop} disabled={!running}>Stop</button>
    </>
  );
}
```

### Use Case 3: Previous value tracking

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  const prevCountRef = useRef(0);

  useEffect(() => {
    prevCountRef.current = count;
  });

  return (
    <p>Now: {count}, Before: {prevCountRef.current}</p>
  );
}
```

---

## `useMemo`

`useMemo` memoizes the **result of a calculation**. It only recomputes when the listed dependencies change.

```jsx
import { useMemo } from 'react';

function ProductList({ products, searchTerm }) {
  const filtered = useMemo(() => {
    console.log('Filtering...'); // only runs when products or searchTerm changes
    return products.filter(p =>
      p.name.toLowerCase().includes(searchTerm.toLowerCase())
    );
  }, [products, searchTerm]);

  return (
    <ul>
      {filtered.map(p => <li key={p.id}>{p.name}</li>)}
    </ul>
  );
}
```

**When to use `useMemo`:**
- The calculation is genuinely expensive (large arrays, complex math)
- The component re-renders often but the dependencies rarely change

**Don't overuse it.** React is fast. Only add `useMemo` when you've measured a performance problem.

---

## `useCallback`

`useCallback` memoizes a **function reference**. It returns the same function instance unless dependencies change.

```jsx
import { useCallback } from 'react';

function TodoList({ todos, onDelete }) {
  // onDelete is stable — same reference every render (unless its deps change)
  const handleDelete = useCallback((id) => {
    onDelete(id);
  }, [onDelete]);

  return (
    <ul>
      {todos.map(todo => (
        <TodoItem key={todo.id} todo={todo} onDelete={handleDelete} />
      ))}
    </ul>
  );
}
```

**Why it matters:** In React, functions are re-created every render. When you pass a new function reference to a child component (especially one wrapped in `React.memo`), it triggers an unnecessary re-render. `useCallback` prevents this.

**Use `useCallback` when:**
- Passing a callback to a memoized child component (`React.memo`)
- The callback is a dependency of a `useEffect`

---

## `useReducer`

`useReducer` is an alternative to `useState` for complex state logic.

```jsx
import { useReducer } from 'react';

// 1. Define the reducer — takes current state and an action, returns new state
function reducer(state, action) {
  switch (action.type) {
    case 'INCREMENT':
      return { count: state.count + 1 };
    case 'DECREMENT':
      return { count: state.count - 1 };
    case 'RESET':
      return { count: 0 };
    default:
      throw new Error(`Unknown action: ${action.type}`);
  }
}

function Counter() {
  // 2. Initialize with useReducer(reducer, initialState)
  const [state, dispatch] = useReducer(reducer, { count: 0 });

  return (
    <div>
      <p>Count: {state.count}</p>
      {/* 3. Dispatch actions to update state */}
      <button onClick={() => dispatch({ type: 'INCREMENT' })}>+</button>
      <button onClick={() => dispatch({ type: 'DECREMENT' })}>−</button>
      <button onClick={() => dispatch({ type: 'RESET' })}>Reset</button>
    </div>
  );
}
```

**`useReducer` vs `useState`:**

| Use `useState` when | Use `useReducer` when |
|--------------------|----------------------|
| State is simple (string, number, boolean) | State is an object with multiple fields |
| Updates are independent | Multiple sub-values update together |
| 1-2 ways to change state | Many different ways to change state |

---

## Full Example — Shopping Cart with `useReducer`

```jsx
import { useReducer } from 'react';

function cartReducer(state, action) {
  switch (action.type) {
    case 'ADD_ITEM':
      return { ...state, items: [...state.items, action.item] };
    case 'REMOVE_ITEM':
      return { ...state, items: state.items.filter(item => item.id !== action.id) };
    case 'CLEAR_CART':
      return { ...state, items: [] };
    default:
      return state;
  }
}

export default function Cart() {
  const [cart, dispatch] = useReducer(cartReducer, { items: [] });

  const products = [
    { id: 1, name: 'Apple', price: 1.5 },
    { id: 2, name: 'Banana', price: 0.75 },
  ];

  const total = cart.items.reduce((sum, item) => sum + item.price, 0);

  return (
    <div>
      <h2>Products</h2>
      {products.map(p => (
        <div key={p.id}>
          {p.name} - ${p.price}
          <button onClick={() => dispatch({ type: 'ADD_ITEM', item: p })}>Add</button>
        </div>
      ))}

      <h2>Cart ({cart.items.length} items) — ${total.toFixed(2)}</h2>
      {cart.items.map((item, i) => (
        <div key={i}>
          {item.name}
          <button onClick={() => dispatch({ type: 'REMOVE_ITEM', id: item.id })}>Remove</button>
        </div>
      ))}
      <button onClick={() => dispatch({ type: 'CLEAR_CART' })}>Clear All</button>
    </div>
  );
}
```

---

## Summary

| Hook | Purpose | Returns |
|------|---------|---------|
| `useRef` | Mutable ref to DOM or value (no re-render) | `{ current: value }` |
| `useMemo` | Memoize a computed value | The computed value |
| `useCallback` | Memoize a function reference | The memoized function |
| `useReducer` | Complex state with multiple update types | `[state, dispatch]` |

---

**Previous:** [useEffect ←](../10-useEffect/README.md) | **Next:** [Context API →](../12-context-api/README.md)
