# 20 — Suspense & Lazy Loading

## What is Lazy Loading?

By default, every component in your app is bundled into a single JavaScript file. On large apps, this makes the initial page load slow — users download code for pages they may never visit.

**Lazy loading** defers loading a component's code until it's actually needed.

---

## `React.lazy`

`React.lazy` lets you define a component that is loaded dynamically:

```jsx
import { lazy } from 'react';

// Normal import — always bundled
import Dashboard from './Dashboard';

// Lazy import — loaded only when rendered
const Dashboard = lazy(() => import('./Dashboard'));
```

The `import('./Dashboard')` returns a Promise that resolves to the module. React handles the rest.

---

## `Suspense`

While a lazy component is loading, React needs to know what to show. That's `Suspense`:

```jsx
import { lazy, Suspense } from 'react';

const HeavyComponent = lazy(() => import('./HeavyComponent'));

function App() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <HeavyComponent />
    </Suspense>
  );
}
```

- `fallback` — shown while the lazy component loads (can be a spinner, skeleton, etc.)
- `Suspense` can wrap multiple lazy components — it shows the fallback until **all** of them are ready

---

## Route-Level Code Splitting

The most impactful use: split by page route.

```jsx
import { lazy, Suspense } from 'react';
import { Routes, Route } from 'react-router-dom';

const Home     = lazy(() => import('./pages/Home'));
const About    = lazy(() => import('./pages/About'));
const Dashboard = lazy(() => import('./pages/Dashboard'));
const Settings = lazy(() => import('./pages/Settings'));

function App() {
  return (
    <Suspense fallback={<div className="page-loader">Loading page...</div>}>
      <Routes>
        <Route path="/"          element={<Home />} />
        <Route path="/about"     element={<About />} />
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/settings"  element={<Settings />} />
      </Routes>
    </Suspense>
  );
}
```

Each page is now a separate bundle. Users only download a page when they navigate to it.

---

## Lazy Load on User Action

You can also load a component only when the user requests it:

```jsx
import { lazy, Suspense, useState } from 'react';

const AnalyticsChart = lazy(() => import('./AnalyticsChart'));

function Dashboard() {
  const [showChart, setShowChart] = useState(false);

  return (
    <div>
      <h1>Dashboard</h1>
      <button onClick={() => setShowChart(true)}>Load Chart</button>

      {showChart && (
        <Suspense fallback={<p>Loading chart...</p>}>
          <AnalyticsChart />
        </Suspense>
      )}
    </div>
  );
}
```

The chart's code is not downloaded until the user clicks "Load Chart".

---

## Named Exports with `lazy`

`React.lazy` expects a default export. For named exports, re-export as default:

```jsx
// Option 1: re-export in the module
// MyComponent.jsx
export const MyComponent = () => <div>...</div>;
export default MyComponent; // add a default export

// Option 2: wrap in lazy
const MyComponent = lazy(() =>
  import('./MyComponent').then(module => ({ default: module.MyComponent }))
);
```

---

## Multiple `Suspense` Boundaries

You can nest `Suspense` boundaries to control loading states independently:

```jsx
function App() {
  return (
    <div>
      <Suspense fallback={<NavSkeleton />}>
        <Navigation />
      </Suspense>

      <Suspense fallback={<ContentSkeleton />}>
        <MainContent />
      </Suspense>

      <Suspense fallback={<SidebarSkeleton />}>
        <Sidebar />
      </Suspense>
    </div>
  );
}
```

Each section loads and shows independently.

---

## Error Handling with Lazy

Lazy loading can fail (e.g., network error). Wrap with an `ErrorBoundary`:

```jsx
import { ErrorBoundary } from 'react-error-boundary';

<ErrorBoundary fallback={<p>Failed to load. Please refresh.</p>}>
  <Suspense fallback={<p>Loading...</p>}>
    <LazyComponent />
  </Suspense>
</ErrorBoundary>
```

---

## Suspense for Data Fetching (React 18+)

In React 18, Suspense can also work with data fetching libraries (like React Query, SWR, Relay) that support it:

```jsx
// With a Suspense-compatible data library
function UserProfile({ userId }) {
  const user = useUserSuspense(userId); // throws a Promise if loading
  return <h1>{user.name}</h1>;
}

// Wrap with Suspense — no need for loading state in the component
<Suspense fallback={<UserSkeleton />}>
  <UserProfile userId={1} />
</Suspense>
```

This is the future direction of React — components can "suspend" while data loads, just like they do while code loads.

---

## Summary

| Concept | Key Point |
|---------|-----------|
| `React.lazy(() => import('./X'))` | Load a component's code on demand |
| `<Suspense fallback={...}>` | Show a fallback while lazy components load |
| Route-level splitting | Most impactful — separate bundle per page |
| Named exports | Wrap in `.then(m => ({ default: m.Name }))` |
| Error boundary | Catch failed lazy loads gracefully |

---

**Previous:** [Portals & Fragments ←](../19-portals-and-fragments/README.md) | **Next:** [Custom Hooks →](../21-custom-hooks/README.md)
