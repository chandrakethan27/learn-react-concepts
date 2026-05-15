# 07 — Conditional Rendering

## What is Conditional Rendering?

Conditional rendering means showing or hiding parts of the UI based on some condition — like a user's login status, a loading state, or a toggle.

React doesn't have special template syntax for this. You use plain JavaScript inside JSX.

---

## Method 1: `if` / `else` (outside JSX)

The most readable approach for complex conditions:

```jsx
function Greeting({ isLoggedIn }) {
  if (isLoggedIn) {
    return <h1>Welcome back!</h1>;
  }
  return <h1>Please log in.</h1>;
}
```

Use this when the entire component output differs based on the condition.

---

## Method 2: Ternary Operator (inside JSX)

Use the ternary `condition ? a : b` inside JSX for inline conditions:

```jsx
function Status({ isOnline }) {
  return (
    <div>
      <span style={{ color: isOnline ? 'green' : 'red' }}>
        {isOnline ? 'Online' : 'Offline'}
      </span>
    </div>
  );
}
```

---

## Method 3: Short-Circuit `&&` (show or show nothing)

When you want to render something OR nothing, use `&&`:

```jsx
function Notification({ hasMessage, message }) {
  return (
    <div>
      <h1>Dashboard</h1>
      {hasMessage && <p className="alert">{message}</p>}
    </div>
  );
}
```

How it works:
- If `hasMessage` is `true`, React renders the `<p>`
- If `hasMessage` is `false`, React renders nothing

**Warning:** Don't use `&&` with `0` or `""` as the condition — they render as `0` and `""` in the browser.

```jsx
// Bug — renders "0" when count is 0
{count && <p>{count} items</p>}

// Fix — use a boolean
{count > 0 && <p>{count} items</p>}
```

---

## Method 4: Nullish / Variable Assignment

Assign JSX to a variable and render it:

```jsx
function App({ role }) {
  let dashboard;

  if (role === 'admin') {
    dashboard = <AdminPanel />;
  } else if (role === 'editor') {
    dashboard = <EditorPanel />;
  } else {
    dashboard = <ReadOnlyView />;
  }

  return (
    <div>
      <Header />
      {dashboard}
    </div>
  );
}
```

---

## Returning `null` to Hide a Component

A component can return `null` to render nothing at all:

```jsx
function ErrorMessage({ error }) {
  if (!error) return null;
  return <p style={{ color: 'red' }}>{error}</p>;
}

// When error is null/undefined, nothing renders
<ErrorMessage error={null} />

// When error has a value, the message shows
<ErrorMessage error="Something went wrong" />
```

---

## Loading States Pattern

A very common real-world pattern:

```jsx
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  // (data fetching in useEffect — covered in topic 10)

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error}</p>;
  if (!user) return <p>No user found.</p>;

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
}
```

This "early return" pattern keeps the happy path clean.

---

## Full Example — Dashboard with Role-Based UI

```jsx
import { useState } from 'react';

function AdminBadge() {
  return <span style={{ background: 'gold', padding: '2px 8px', borderRadius: '4px' }}>Admin</span>;
}

function Dashboard({ user }) {
  const isAdmin = user.role === 'admin';
  const isLoggedIn = !!user.name;

  if (!isLoggedIn) {
    return <p>Please log in to view the dashboard.</p>;
  }

  return (
    <div>
      <h1>Hello, {user.name}! {isAdmin && <AdminBadge />}</h1>

      {isAdmin ? (
        <p>You have full access to all settings.</p>
      ) : (
        <p>You have read-only access.</p>
      )}

      {user.notifications > 0 && (
        <p>You have {user.notifications} unread notification(s).</p>
      )}
    </div>
  );
}

export default function App() {
  const [user, setUser] = useState({ name: '', role: 'viewer', notifications: 0 });

  return (
    <div>
      <button onClick={() => setUser({ name: 'Alice', role: 'admin', notifications: 3 })}>
        Log in as Admin
      </button>
      <button onClick={() => setUser({ name: 'Bob', role: 'viewer', notifications: 0 })}>
        Log in as Viewer
      </button>
      <button onClick={() => setUser({ name: '', role: 'viewer', notifications: 0 })}>
        Log out
      </button>
      <hr />
      <Dashboard user={user} />
    </div>
  );
}
```

---

## Summary

| Technique | When to Use |
|-----------|------------|
| `if/else` outside JSX | When the whole return value differs |
| Ternary `a ? b : c` | Show one thing OR another inside JSX |
| Short-circuit `&&` | Show something OR nothing |
| Variable assignment | Complex multi-branch conditions |
| Return `null` | Hide a component entirely |

---

**Previous:** [Event Handling ←](../06-event-handling/README.md) | **Next:** [Lists and Keys →](../08-lists-and-keys/README.md)
