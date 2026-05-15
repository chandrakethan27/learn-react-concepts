# 14 — Performance Optimization

## When to Optimize

React is fast by default. Only optimize when you have a measurable problem.

> **Rule:** Measure first, optimize second. Use the React DevTools Profiler to find actual bottlenecks before adding complexity.

---

## Why Components Re-render

A component re-renders when:
1. Its **state** changes
2. Its **props** change
3. Its **parent** re-renders

Most re-renders are fast and not a problem. Optimization only matters when:
- You're rendering hundreds of items
- The component does heavy computation
- The UI is visibly lagging

---

## `React.memo` — Skip Unnecessary Re-renders

By default, every time a parent re-renders, all its children re-render too — even if their props didn't change.

`React.memo` wraps a component and tells React: "Only re-render this if the props actually changed."

```jsx
import { memo } from 'react';

const ExpensiveCard = memo(function ExpensiveCard({ title, description }) {
  console.log('ExpensiveCard rendered');
  return (
    <div>
      <h3>{title}</h3>
      <p>{description}</p>
    </div>
  );
});

// Now ExpensiveCard only re-renders if title or description changes
```

**Important:** `React.memo` does a **shallow comparison** of props. For objects and arrays, make sure you're passing the same reference (use `useMemo` or `useCallback` for that).

---

## `useMemo` — Memoize Expensive Computations

```jsx
import { useMemo } from 'react';

function ProductList({ products, filter }) {
  // Only recalculates when products or filter changes
  const filtered = useMemo(() => {
    return products
      .filter(p => p.category === filter)
      .sort((a, b) => a.price - b.price);
  }, [products, filter]);

  return filtered.map(p => <div key={p.id}>{p.name}</div>);
}
```

Without `useMemo`, this would recalculate on every render — even if `products` and `filter` didn't change.

---

## `useCallback` — Stable Function References

When you pass a function to a memoized child, you need the function reference to be stable:

```jsx
import { useCallback, memo } from 'react';

const Button = memo(function Button({ onClick, label }) {
  console.log('Button rendered');
  return <button onClick={onClick}>{label}</button>;
});

function Parent() {
  const [count, setCount] = useState(0);

  // Without useCallback: new function reference every render → Button re-renders
  // With useCallback: same reference → Button skips re-render
  const handleClick = useCallback(() => {
    console.log('clicked');
  }, []); // no dependencies — function never changes

  return (
    <div>
      <p>{count}</p>
      <button onClick={() => setCount(c => c + 1)}>Increment</button>
      <Button onClick={handleClick} label="Stable Button" />
    </div>
  );
}
```

---

## Code Splitting

By default, your entire app is bundled into one JavaScript file. For large apps, this means users download everything upfront — even pages they may never visit.

**Code splitting** breaks your bundle into smaller chunks that load on demand.

---

## `React.lazy` + `Suspense`

Load a component only when it's needed:

```jsx
import { lazy, Suspense } from 'react';

// This component is NOT loaded until it's rendered
const HeavyChart = lazy(() => import('./HeavyChart'));

function Dashboard() {
  const [showChart, setShowChart] = useState(false);

  return (
    <div>
      <button onClick={() => setShowChart(true)}>Show Chart</button>

      {showChart && (
        <Suspense fallback={<p>Loading chart...</p>}>
          <HeavyChart />
        </Suspense>
      )}
    </div>
  );
}
```

`Suspense` shows the fallback while the lazy component loads. This is covered more in topic 20.

---

## Route-Level Code Splitting

The most impactful place to code-split is at the route level:

```jsx
import { lazy, Suspense } from 'react';
import { Routes, Route } from 'react-router-dom';

const Home = lazy(() => import('./pages/Home'));
const Dashboard = lazy(() => import('./pages/Dashboard'));
const Settings = lazy(() => import('./pages/Settings'));

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/settings" element={<Settings />} />
      </Routes>
    </Suspense>
  );
}
```

Each page is now a separate chunk — users only download the pages they visit.

---

## Virtualization — Rendering Large Lists

If you need to render thousands of items, only render the ones visible in the viewport.

Use the **react-window** or **@tanstack/virtual** library:

```bash
npm install react-window
```

```jsx
import { FixedSizeList } from 'react-window';

function Row({ index, style }) {
  return <div style={style}>Row {index}</div>;
}

function HugeList() {
  return (
    <FixedSizeList
      height={400}      // visible height
      itemCount={10000} // total items
      itemSize={35}     // height of each item
      width="100%"
    >
      {Row}
    </FixedSizeList>
  );
}
```

Only ~15 DOM nodes exist at once, regardless of the list size.

---

## Common Anti-Patterns to Avoid

### Creating objects/functions in render

```jsx
// Bad — new object every render, breaks React.memo on child
<UserCard style={{ color: 'red' }} />

// Good — stable reference
const cardStyle = { color: 'red' };
<UserCard style={cardStyle} />
```

### Unnecessary state

```jsx
// Bad — derived value stored as state
const [fullName, setFullName] = useState(`${firstName} ${lastName}`);

// Good — compute it directly (React is fast enough)
const fullName = `${firstName} ${lastName}`;
```

---

## Summary

| Tool | Prevents |
|------|---------|
| `React.memo` | Child re-rendering when props didn't change |
| `useMemo` | Re-running expensive calculations |
| `useCallback` | Creating new function references on every render |
| `React.lazy` + `Suspense` | Loading unused code upfront |
| Virtualization | DOM bloat from huge lists |

---

**Previous:** [React Router ←](../13-react-router/README.md) | **Next:** [Refs →](../15-refs/README.md)
