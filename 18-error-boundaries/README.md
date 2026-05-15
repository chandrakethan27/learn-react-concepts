# 18 — Error Boundaries

## The Problem

By default, if a JavaScript error is thrown during rendering, React unmounts the entire component tree — the user sees a blank page.

**Error Boundaries** are a way to catch JavaScript errors in a part of the UI, log them, and display a fallback UI instead of crashing the whole app.

---

## What Error Boundaries Catch

- Errors during rendering
- Errors in lifecycle methods
- Errors in constructors of child components

## What They DON'T Catch

- Errors in event handlers (use try/catch there)
- Errors in async code (setTimeout, fetch)
- Server-side rendering errors
- Errors in the error boundary itself

---

## Writing an Error Boundary

Error boundaries must be **class components** — there's no hook equivalent yet (as of React 18).

```jsx
import { Component } from 'react';

class ErrorBoundary extends Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  // Called when a child throws — updates state to show fallback
  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  // Called with error info — good place to log to an error service
  componentDidCatch(error, info) {
    console.error('Error caught by boundary:', error);
    console.error('Component stack:', info.componentStack);
    // logErrorToService(error, info); // e.g., Sentry
  }

  render() {
    if (this.state.hasError) {
      return (
        <div style={{ padding: '24px', border: '1px solid red', borderRadius: '8px' }}>
          <h2>Something went wrong.</h2>
          <p>{this.state.error?.message}</p>
          <button onClick={() => this.setState({ hasError: false, error: null })}>
            Try again
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}
```

---

## Using an Error Boundary

Wrap any part of your component tree:

```jsx
function App() {
  return (
    <div>
      <Header />

      <ErrorBoundary>
        <ProductList />       {/* If this crashes, only this section fails */}
      </ErrorBoundary>

      <ErrorBoundary>
        <UserRecommendations /> {/* Independent — crashes here don't affect ProductList */}
      </ErrorBoundary>

      <Footer />
    </div>
  );
}
```

The key insight: wrap **sections independently** so one crash doesn't take down the whole page.

---

## Custom Fallback via Props

```jsx
class ErrorBoundary extends Component {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback || <p>Something went wrong.</p>;
    }
    return this.props.children;
  }
}

// Usage with custom fallback
<ErrorBoundary fallback={<div>Failed to load chart. Please refresh.</div>}>
  <AnalyticsChart />
</ErrorBoundary>
```

---

## Error Handling in Event Handlers

Error boundaries don't catch errors in event handlers. Use try/catch there:

```jsx
function SubmitButton() {
  const [error, setError] = useState(null);

  async function handleClick() {
    try {
      await submitForm();
    } catch (err) {
      setError(err.message);
    }
  }

  return (
    <>
      <button onClick={handleClick}>Submit</button>
      {error && <p style={{ color: 'red' }}>{error}</p>}
    </>
  );
}
```

---

## `react-error-boundary` Library

A popular library that provides a modern, hook-friendly API:

```bash
npm install react-error-boundary
```

```jsx
import { ErrorBoundary } from 'react-error-boundary';

function ErrorFallback({ error, resetErrorBoundary }) {
  return (
    <div>
      <p>Error: {error.message}</p>
      <button onClick={resetErrorBoundary}>Retry</button>
    </div>
  );
}

function App() {
  return (
    <ErrorBoundary
      FallbackComponent={ErrorFallback}
      onError={(error, info) => logError(error, info)}
      onReset={() => { /* reset app state here */ }}
    >
      <MyComponent />
    </ErrorBoundary>
  );
}
```

---

## Full Example — Simulating a Crash

```jsx
import { Component, useState } from 'react';

class ErrorBoundary extends Component {
  state = { hasError: false };

  static getDerivedStateFromError() { return { hasError: true }; }

  render() {
    if (this.state.hasError) {
      return (
        <div style={{ background: '#fee', padding: '16px' }}>
          <p>This widget crashed.</p>
          <button onClick={() => this.setState({ hasError: false })}>Reset</button>
        </div>
      );
    }
    return this.props.children;
  }
}

function BuggyComponent({ shouldCrash }) {
  if (shouldCrash) throw new Error('I crashed!');
  return <p>I am working fine.</p>;
}

export default function App() {
  const [crash, setCrash] = useState(false);

  return (
    <div>
      <button onClick={() => setCrash(true)}>Trigger Crash</button>
      <ErrorBoundary>
        <BuggyComponent shouldCrash={crash} />
      </ErrorBoundary>
      <p>This text is outside the boundary — it always shows.</p>
    </div>
  );
}
```

---

## Summary

| Concept | Key Point |
|---------|-----------|
| Error Boundary | A class component that catches render errors in children |
| `getDerivedStateFromError` | Called on error — return new state to show fallback |
| `componentDidCatch` | Called with error details — for logging |
| Wrapping strategy | Wrap sections independently for isolated failures |
| Event handlers | Use try/catch — error boundaries don't catch these |

---

**Previous:** [Render Props ←](../17-render-props/README.md) | **Next:** [Portals & Fragments →](../19-portals-and-fragments/README.md)
