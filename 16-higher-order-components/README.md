# 16 — Higher-Order Components (HOC)

## What is a Higher-Order Component?

A **Higher-Order Component** is a function that:
- Takes a component as input
- Returns a **new, enhanced component**

```
const EnhancedComponent = withSomething(OriginalComponent);
```

HOCs are a pattern for **reusing component logic** without modifying the original component.

---

## A Simple Example

Imagine you want to add a loading spinner to several components. Instead of copying the loading logic into each one, you create a HOC:

```jsx
function withLoading(Component) {
  // Returns a new component that wraps the original
  return function WithLoading({ isLoading, ...props }) {
    if (isLoading) return <p>Loading...</p>;
    return <Component {...props} />;
  };
}

// Original components — no loading logic
function UserList({ users }) {
  return <ul>{users.map(u => <li key={u.id}>{u.name}</li>)}</ul>;
}

function ProductGrid({ products }) {
  return <div>{products.map(p => <div key={p.id}>{p.name}</div>)}</div>;
}

// Enhanced versions with loading built in
const UserListWithLoading = withLoading(UserList);
const ProductGridWithLoading = withLoading(ProductGrid);

// Usage
<UserListWithLoading isLoading={true} users={[]} />
<ProductGridWithLoading isLoading={false} products={products} />
```

---

## Naming Convention

HOCs are conventionally named `withSomething`:
- `withAuth`
- `withLoading`
- `withTheme`
- `withErrorBoundary`

---

## HOC: withAuth (Authentication Guard)

```jsx
import { useNavigate } from 'react-router-dom';
import { useEffect } from 'react';

function withAuth(Component) {
  return function ProtectedComponent(props) {
    const { user } = useAuth(); // your auth context
    const navigate = useNavigate();

    useEffect(() => {
      if (!user) navigate('/login');
    }, [user, navigate]);

    if (!user) return null;
    return <Component {...props} />;
  };
}

const ProtectedDashboard = withAuth(Dashboard);
```

---

## HOC: withLogger (Prop Change Logging)

Useful for debugging — logs whenever a component's props change:

```jsx
function withLogger(Component) {
  return function LoggedComponent(props) {
    useEffect(() => {
      console.log(`[${Component.displayName || Component.name}] rendered with:`, props);
    });

    return <Component {...props} />;
  };
}

const LoggedButton = withLogger(Button);
```

---

## HOC: withErrorBoundary

```jsx
class ErrorBoundaryInner extends React.Component {
  state = { hasError: false, error: null };

  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  render() {
    if (this.state.hasError) {
      return <p>Something went wrong: {this.state.error.message}</p>;
    }
    return this.props.children;
  }
}

function withErrorBoundary(Component, fallback) {
  return function SafeComponent(props) {
    return (
      <ErrorBoundaryInner fallback={fallback}>
        <Component {...props} />
      </ErrorBoundaryInner>
    );
  };
}
```

---

## Rules and Best Practices

### 1. Don't modify the original component

```jsx
// Wrong — mutating the original
function withLogging(Component) {
  Component.prototype.componentDidUpdate = function() { /* ... */ };
  return Component;
}

// Correct — create a new component
function withLogging(Component) {
  return function(props) {
    useEffect(() => { console.log('Updated'); });
    return <Component {...props} />;
  };
}
```

### 2. Pass through all props

```jsx
function withSomething(Component) {
  return function({ extraProp, ...rest }) {
    return <Component {...rest} />; // pass through all other props
  };
}
```

### 3. Set `displayName` for easier debugging

```jsx
function withLoading(Component) {
  function WithLoading({ isLoading, ...props }) {
    if (isLoading) return <p>Loading...</p>;
    return <Component {...props} />;
  }

  WithLoading.displayName = `WithLoading(${Component.displayName || Component.name})`;
  return WithLoading;
}
```

### 4. Don't use HOCs inside render

```jsx
// Wrong — creates a new component on every render
function Parent() {
  const EnhancedFoo = withSomething(Foo); // DON'T do this inside a component
  return <EnhancedFoo />;
}

// Correct — create it outside the component
const EnhancedFoo = withSomething(Foo);

function Parent() {
  return <EnhancedFoo />;
}
```

---

## HOC vs Custom Hooks vs Render Props

All three solve the same problem: reusing logic. In modern React, **custom hooks** are the preferred approach because they're simpler.

| Approach | When to Prefer |
|----------|---------------|
| HOC | When you need to add wrapper JSX (e.g., error boundary, auth guard) |
| Custom Hook | When you only need to share stateful logic — no wrapper needed |
| Render Props | Rarely; custom hooks replaced this pattern |

---

## Summary

| Concept | Key Point |
|---------|-----------|
| HOC | Function that takes a component and returns a new one |
| Naming | `withSomething(Component)` |
| Pass all props | Spread `{...props}` to the wrapped component |
| Don't mutate | Create a new component; don't modify the original |
| Modern alternative | Custom hooks (topic 21) |

---

**Previous:** [Refs ←](../15-refs/README.md) | **Next:** [Render Props →](../17-render-props/README.md)
