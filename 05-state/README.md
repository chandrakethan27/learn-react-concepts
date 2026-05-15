# 05 — State

## What is State?

**State** is data that lives inside a component and can change over time.

When state changes, React re-renders the component to reflect the new data.

```
props = data passed IN from the parent (read-only)
state = data that lives INSIDE the component (can change)
```

---

## `useState` Hook

To add state to a functional component, use the `useState` hook.

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>+1</button>
    </div>
  );
}
```

### Breaking it down:

```jsx
const [count, setCount] = useState(0);
//     ^         ^                 ^
//  current   function to      initial
//   value    update it        value
```

`useState` returns an array with two items:
1. The **current value** of the state
2. A **setter function** to update it

---

## The Golden Rule

**Never mutate state directly.** Always use the setter function.

```jsx
// Wrong — React won't know the value changed
count = count + 1;

// Correct
setCount(count + 1);
```

---

## Functional Update Pattern

When the new state depends on the old state, use the functional form:

```jsx
// Risky — may use a stale value
setCount(count + 1);

// Safe — always gets the latest value
setCount(prevCount => prevCount + 1);
```

Use the functional form whenever you're computing new state from old state.

---

## State with Different Types

### Boolean (toggle)

```jsx
function Toggle() {
  const [isOn, setIsOn] = useState(false);

  return (
    <button onClick={() => setIsOn(prev => !prev)}>
      {isOn ? 'ON' : 'OFF'}
    </button>
  );
}
```

### String

```jsx
function NameDisplay() {
  const [name, setName] = useState('Alice');

  return (
    <div>
      <p>Hello, {name}!</p>
      <button onClick={() => setName('Bob')}>Switch to Bob</button>
    </div>
  );
}
```

### Object

When state is an object, always spread the old state and override only what changed:

```jsx
function UserForm() {
  const [user, setUser] = useState({ name: '', email: '' });

  return (
    <div>
      <input
        value={user.name}
        onChange={e => setUser({ ...user, name: e.target.value })}
        placeholder="Name"
      />
      <input
        value={user.email}
        onChange={e => setUser({ ...user, email: e.target.value })}
        placeholder="Email"
      />
      <p>{user.name} — {user.email}</p>
    </div>
  );
}
```

### Array

```jsx
function TodoList() {
  const [todos, setTodos] = useState(['Buy milk', 'Walk the dog']);

  const addTodo = () => {
    setTodos(prev => [...prev, 'New todo']);
  };

  const removeTodo = (index) => {
    setTodos(prev => prev.filter((_, i) => i !== index));
  };

  return (
    <div>
      {todos.map((todo, i) => (
        <div key={i}>
          <span>{todo}</span>
          <button onClick={() => removeTodo(i)}>Remove</button>
        </div>
      ))}
      <button onClick={addTodo}>Add Todo</button>
    </div>
  );
}
```

---

## Multiple State Variables

You can call `useState` multiple times — each call manages its own independent state:

```jsx
function Form() {
  const [name, setName] = useState('');
  const [age, setAge] = useState(0);
  const [submitted, setSubmitted] = useState(false);

  // ...
}
```

---

## State is Local

Each component instance has its own independent state:

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  return (
    <div>
      <p>{count}</p>
      <button onClick={() => setCount(c => c + 1)}>+1</button>
    </div>
  );
}

// Both counters are independent — changing one doesn't affect the other
export default function App() {
  return (
    <>
      <Counter />
      <Counter />
    </>
  );
}
```

---

## Re-rendering

When you call a setter function, React:
1. Updates the state value
2. Re-renders the component (runs the function again)
3. Updates the DOM with only what changed

React **batches** multiple state updates in the same event handler for performance.

---

## Full Example — Shopping Cart

```jsx
import { useState } from 'react';

const PRODUCTS = [
  { id: 1, name: 'Apple', price: 1.5 },
  { id: 2, name: 'Banana', price: 0.75 },
  { id: 3, name: 'Cherry', price: 3.0 },
];

export default function App() {
  const [cart, setCart] = useState([]);

  const addToCart = (product) => {
    setCart(prev => [...prev, product]);
  };

  const total = cart.reduce((sum, item) => sum + item.price, 0);

  return (
    <div>
      <h2>Products</h2>
      {PRODUCTS.map(p => (
        <div key={p.id}>
          {p.name} — ${p.price}
          <button onClick={() => addToCart(p)}>Add</button>
        </div>
      ))}

      <h2>Cart ({cart.length} items)</h2>
      {cart.map((item, i) => <p key={i}>{item.name}</p>)}
      <strong>Total: ${total.toFixed(2)}</strong>
    </div>
  );
}
```

---

## Summary

| Concept | Key Point |
|---------|-----------|
| `useState(initial)` | Returns `[value, setter]` |
| Setter | Triggers a re-render with the new value |
| Never mutate directly | Always call the setter |
| Functional update | `setX(prev => ...)` — safe when new value depends on old |
| Objects/arrays | Always spread: `{ ...old, newField: value }` |
| State is local | Each component instance has its own state |

---

**Previous:** [Props ←](../04-props/README.md) | **Next:** [Event Handling →](../06-event-handling/README.md)
