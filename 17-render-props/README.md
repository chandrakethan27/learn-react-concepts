# 17 — Render Props

## What is a Render Prop?

A **render prop** is a prop that is a function. Instead of a component rendering its own fixed UI, it calls the function to let the parent control what gets rendered — while the component provides the data or behavior.

```jsx
<DataProvider render={(data) => <DisplayComponent data={data} />} />
```

It's a pattern for sharing logic between components.

---

## A Simple Example: Mouse Tracker

```jsx
import { useState } from 'react';

// This component tracks the mouse — but YOU decide how to use the position
function MouseTracker({ render }) {
  const [position, setPosition] = useState({ x: 0, y: 0 });

  function handleMouseMove(e) {
    setPosition({ x: e.clientX, y: e.clientY });
  }

  return (
    <div onMouseMove={handleMouseMove} style={{ height: '300px', background: '#f5f5f5' }}>
      {render(position)}  {/* call the render prop with the shared data */}
    </div>
  );
}

// Usage — you control what is rendered with the position data
function App() {
  return (
    <MouseTracker
      render={({ x, y }) => (
        <p>Mouse is at: {x}, {y}</p>
      )}
    />
  );
}
```

Different consumers can use the same tracking logic to display different things:

```jsx
// One component shows coordinates as text
<MouseTracker render={({ x, y }) => <p>{x}, {y}</p>} />

// Another moves an element
<MouseTracker render={({ x, y }) => (
  <img src="cursor.svg" style={{ position: 'absolute', left: x, top: y }} />
)} />
```

---

## Using `children` as the Render Prop

A more readable pattern — use `children` instead of a custom prop named `render`:

```jsx
function Toggle({ children }) {
  const [on, setOn] = useState(false);
  const toggle = () => setOn(prev => !prev);

  return children({ on, toggle }); // call children as a function
}

// Usage — looks clean and readable
function App() {
  return (
    <Toggle>
      {({ on, toggle }) => (
        <div>
          <p>The toggle is {on ? 'ON' : 'OFF'}</p>
          <button onClick={toggle}>Toggle</button>
        </div>
      )}
    </Toggle>
  );
}
```

---

## Real Example: Data Fetcher

```jsx
import { useState, useEffect } from 'react';

function DataFetcher({ url, render }) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch(url)
      .then(res => res.json())
      .then(data => { setData(data); setLoading(false); })
      .catch(err => { setError(err.message); setLoading(false); });
  }, [url]);

  return render({ data, loading, error });
}

// Usage 1 — render a user
<DataFetcher
  url="/api/user/1"
  render={({ data, loading, error }) => {
    if (loading) return <p>Loading...</p>;
    if (error) return <p>Error: {error}</p>;
    return <h1>{data.name}</h1>;
  }}
/>

// Usage 2 — render a product with the same fetcher
<DataFetcher
  url="/api/product/42"
  render={({ data, loading }) =>
    loading ? <Spinner /> : <ProductCard product={data} />
  }
/>
```

---

## Render Props vs Custom Hooks

Both patterns share logic, but custom hooks are simpler for most cases:

```jsx
// Render Prop
<DataFetcher url="/api/user" render={({ data }) => <p>{data.name}</p>} />

// Custom Hook (same logic, cleaner)
function useFetch(url) { /* ... */ }

function UserDisplay() {
  const { data, loading } = useFetch('/api/user');
  if (loading) return <p>Loading...</p>;
  return <p>{data.name}</p>;
}
```

**When render props still shine:** when you need the shared behavior to affect **what is rendered** (not just data), or when multiple children need the same behavior with different UIs in the same render tree.

---

## Summary

| Concept | Key Point |
|---------|-----------|
| Render prop | A prop that is a function — receives data, returns JSX |
| Pattern | Component manages behavior, consumer controls UI |
| `children` as function | `{({ data }) => <div>{data}</div>}` |
| Modern alternative | Custom hooks (topic 21) |

---

**Previous:** [Higher-Order Components ←](../16-higher-order-components/README.md) | **Next:** [Error Boundaries →](../18-error-boundaries/README.md)
