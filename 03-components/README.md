# 03 — Components

## What is a Component?

A **component** is a reusable piece of UI. It's a JavaScript function that returns JSX.

Think of components like custom HTML tags you define yourself.

```jsx
// You define this
function Button() {
  return <button>Click me</button>;
}

// Then use it like an HTML tag
function App() {
  return (
    <div>
      <Button />
      <Button />
      <Button />
    </div>
  );
}
```

---

## Functional Components (Modern React)

The standard way to write a component today is as a plain JavaScript function:

```jsx
function Greeting() {
  return <h1>Hello, World!</h1>;
}
```

Or with an arrow function:

```jsx
const Greeting = () => {
  return <h1>Hello, World!</h1>;
};
```

**Rules:**
- The function name must start with a **capital letter** (React uses this to tell components apart from regular HTML tags)
- It must return JSX (or `null` to render nothing)

---

## Class Components (Legacy)

Before React 16.8, components were written as ES6 classes. You'll still see this in older codebases.

```jsx
import React, { Component } from 'react';

class Greeting extends Component {
  render() {
    return <h1>Hello, World!</h1>;
  }
}
```

Modern React uses functional components with hooks. **You should prefer functional components** for all new code.

---

## Composing Components

You build complex UIs by nesting components inside each other.

```jsx
function Avatar() {
  return <img src="https://i.pravatar.cc/60" alt="Avatar" />;
}

function Username() {
  return <p>Alice Johnson</p>;
}

function UserCard() {
  return (
    <div className="card">
      <Avatar />
      <Username />
    </div>
  );
}

function App() {
  return (
    <div>
      <h1>Team Members</h1>
      <UserCard />
      <UserCard />
    </div>
  );
}
```

---

## Component vs Element

| Term | What it is |
|------|-----------|
| Component | The function/class definition (`function Button() {...}`) |
| Element | An instance of a component in JSX (`<Button />`) |

You define a component once, use it (as elements) many times.

---

## Returning `null`

A component can return `null` to render nothing:

```jsx
function Alert({ show, message }) {
  if (!show) return null;
  return <div className="alert">{message}</div>;
}
```

---

## File Structure Convention

Each component usually lives in its own file:

```
src/
├── App.jsx
├── components/
│   ├── Header.jsx
│   ├── Button.jsx
│   └── UserCard.jsx
```

```jsx
// Button.jsx
export default function Button() {
  return <button>Click me</button>;
}

// App.jsx
import Button from './components/Button';

function App() {
  return <Button />;
}
```

---

## Full Example

```jsx
function Badge({ label }) {
  return (
    <span style={{
      backgroundColor: '#e0f0ff',
      padding: '2px 8px',
      borderRadius: '12px',
      fontSize: '12px',
    }}>
      {label}
    </span>
  );
}

function ProductCard() {
  return (
    <div style={{ border: '1px solid #ccc', padding: '16px', width: '200px' }}>
      <img src="https://via.placeholder.com/200x100" alt="Product" />
      <h3>Wireless Headphones</h3>
      <Badge label="New" />
      <p>$99.99</p>
      <button>Add to Cart</button>
    </div>
  );
}

export default function App() {
  return (
    <div style={{ display: 'flex', gap: '16px' }}>
      <ProductCard />
      <ProductCard />
    </div>
  );
}
```

---

## Summary

| Concept | Key Point |
|---------|-----------|
| Functional component | A function that returns JSX |
| Capital letter name | Required — `Button`, not `button` |
| Composition | Components can use other components |
| Reusability | Define once, use many times |
| Return `null` | Renders nothing |

---

**Previous:** [JSX ←](../02-jsx/README.md) | **Next:** [Props →](../04-props/README.md)
