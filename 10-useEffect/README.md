# 10 — useEffect

## What is useEffect?

`useEffect` lets you run **side effects** — code that interacts with the world outside of React's rendering.

Side effects include:
- Fetching data from an API
- Setting up a timer or interval
- Subscribing to events
- Directly manipulating the DOM
- Logging

```jsx
import { useEffect } from 'react';

useEffect(() => {
  // Your side effect code here
});
```

---

## The Three Forms of useEffect

### 1. No dependency array — runs after every render

```jsx
useEffect(() => {
  console.log('Runs after every render');
});
```

Rarely what you want. Avoid this unless you intentionally need it every render.

### 2. Empty dependency array `[]` — runs once on mount

```jsx
useEffect(() => {
  console.log('Runs once when the component mounts');
}, []);
```

Use this for one-time setup: fetching initial data, setting up subscriptions.

### 3. Dependency array `[a, b]` — runs when listed values change

```jsx
useEffect(() => {
  console.log('Runs when userId changes');
}, [userId]);
```

Runs once on mount, then again whenever `userId` changes.

---

## Fetching Data

The most common use case:

```jsx
import { useState, useEffect } from 'react';

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    setLoading(true);

    fetch(`https://jsonplaceholder.typicode.com/users/${userId}`)
      .then(res => res.json())
      .then(data => {
        setUser(data);
        setLoading(false);
      });
  }, [userId]); // Re-runs whenever userId changes

  if (loading) return <p>Loading...</p>;
  return <h1>{user.name}</h1>;
}
```

---

## Cleanup Function

Some effects need to be "undone" when the component unmounts or before the effect runs again.

Return a **cleanup function** from your effect:

```jsx
useEffect(() => {
  const timerId = setInterval(() => {
    console.log('Tick');
  }, 1000);

  // Cleanup: runs when component unmounts or before the next effect
  return () => {
    clearInterval(timerId);
  };
}, []);
```

Common cleanup scenarios:

| Effect | Cleanup |
|--------|---------|
| `setInterval` | `clearInterval(id)` |
| `setTimeout` | `clearTimeout(id)` |
| Event listener | `removeEventListener(...)` |
| WebSocket | `socket.close()` |
| Subscription | `unsubscribe()` |

---

## Event Listeners

```jsx
function WindowSize() {
  const [size, setSize] = useState({
    width: window.innerWidth,
    height: window.innerHeight,
  });

  useEffect(() => {
    function handleResize() {
      setSize({ width: window.innerWidth, height: window.innerHeight });
    }

    window.addEventListener('resize', handleResize);

    return () => window.removeEventListener('resize', handleResize); // cleanup
  }, []);

  return <p>{size.width} x {size.height}</p>;
}
```

---

## Document Title

```jsx
function Page({ title }) {
  useEffect(() => {
    document.title = title;

    return () => {
      document.title = 'My App'; // restore on unmount
    };
  }, [title]);

  return <h1>{title}</h1>;
}
```

---

## The Async Pattern

You can't make the effect callback `async` directly. Instead, define an async function inside and call it:

```jsx
useEffect(() => {
  async function loadData() {
    try {
      const response = await fetch('/api/data');
      const data = await response.json();
      setData(data);
    } catch (err) {
      setError(err.message);
    } finally {
      setLoading(false);
    }
  }

  loadData();
}, []);
```

---

## Race Condition Fix with Cleanup

When fetching data that depends on a prop, a fast user can trigger multiple fetches. Use a cleanup flag:

```jsx
useEffect(() => {
  let cancelled = false;

  fetch(`/api/users/${userId}`)
    .then(res => res.json())
    .then(data => {
      if (!cancelled) setUser(data); // ignore response if effect was cleaned up
    });

  return () => {
    cancelled = true;
  };
}, [userId]);
```

---

## Effect vs Event Handler

| Situation | Use |
|-----------|-----|
| User clicks a button | Event handler |
| Something happened in the component | `useEffect` |
| Data needs to load when component mounts | `useEffect` with `[]` |
| Data needs to sync with a changing prop | `useEffect` with `[prop]` |

---

## Full Example — Live Search

```jsx
import { useState, useEffect } from 'react';

export default function LiveSearch() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    if (!query.trim()) {
      setResults([]);
      return;
    }

    setLoading(true);
    const timer = setTimeout(() => {
      fetch(`https://jsonplaceholder.typicode.com/users?q=${query}`)
        .then(res => res.json())
        .then(data => {
          setResults(data.slice(0, 5));
          setLoading(false);
        });
    }, 300); // debounce — wait 300ms after user stops typing

    return () => clearTimeout(timer); // cancel previous timer on new keystroke
  }, [query]);

  return (
    <div>
      <input
        value={query}
        onChange={e => setQuery(e.target.value)}
        placeholder="Search users..."
      />
      {loading && <p>Searching...</p>}
      <ul>
        {results.map(user => <li key={user.id}>{user.name}</li>)}
      </ul>
    </div>
  );
}
```

---

## Summary

| Dependency Array | When Effect Runs |
|-----------------|-----------------|
| None | After every render |
| `[]` | Once on mount |
| `[a, b]` | On mount + when `a` or `b` changes |

| Key Rule | Explanation |
|----------|------------|
| Return a cleanup function | To undo subscriptions, timers, listeners |
| Include all dependencies | Anything used inside the effect goes in the array |
| No async effect directly | Define async function inside and call it |

---

**Previous:** [Forms ←](../09-forms/README.md) | **Next:** [Hooks →](../11-hooks/README.md)
