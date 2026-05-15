# 21 — Custom Hooks

## What is a Custom Hook?

A **custom hook** is a JavaScript function whose name starts with `use` and that calls other hooks inside it.

They let you **extract and reuse stateful logic** across multiple components — without any extra abstraction like HOCs or render props.

```jsx
// A custom hook
function useCounter(initialValue = 0) {
  const [count, setCount] = useState(initialValue);

  const increment = () => setCount(c => c + 1);
  const decrement = () => setCount(c => c - 1);
  const reset = () => setCount(initialValue);

  return { count, increment, decrement, reset };
}

// Use it in any component
function Counter() {
  const { count, increment, decrement, reset } = useCounter(10);

  return (
    <div>
      <p>{count}</p>
      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
      <button onClick={reset}>Reset</button>
    </div>
  );
}
```

---

## Why Custom Hooks?

If you find yourself copying the same `useState` + `useEffect` pattern into multiple components, extract it into a custom hook.

**Before:** Logic duplicated in every component

```jsx
function UserProfile() {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  useEffect(() => { /* fetch user */ }, []);
  // ...
}

function ProductDetail() {
  const [product, setProduct] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  useEffect(() => { /* fetch product */ }, []);
  // ...
}
```

**After:** Logic in one custom hook, used everywhere

```jsx
function useFetch(url) { /* defined once */ }

function UserProfile() {
  const { data: user, loading, error } = useFetch('/api/user/1');
}

function ProductDetail() {
  const { data: product, loading, error } = useFetch('/api/product/42');
}
```

---

## `useFetch` — Data Fetching Hook

```jsx
import { useState, useEffect } from 'react';

function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    let cancelled = false;

    setLoading(true);
    setError(null);

    fetch(url)
      .then(res => {
        if (!res.ok) throw new Error(`HTTP error: ${res.status}`);
        return res.json();
      })
      .then(data => { if (!cancelled) { setData(data); setLoading(false); } })
      .catch(err => { if (!cancelled) { setError(err.message); setLoading(false); } });

    return () => { cancelled = true; };
  }, [url]);

  return { data, loading, error };
}

// Usage
function UserCard({ userId }) {
  const { data: user, loading, error } = useFetch(`/api/users/${userId}`);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error}</p>;
  return <h1>{user.name}</h1>;
}
```

---

## `useLocalStorage` — Persist State in localStorage

```jsx
import { useState } from 'react';

function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    try {
      const stored = window.localStorage.getItem(key);
      return stored !== null ? JSON.parse(stored) : initialValue;
    } catch {
      return initialValue;
    }
  });

  function setStoredValue(newValue) {
    setValue(newValue);
    window.localStorage.setItem(key, JSON.stringify(newValue));
  }

  return [value, setStoredValue];
}

// Usage — works exactly like useState, but persists across page reloads
function ThemeToggle() {
  const [theme, setTheme] = useLocalStorage('theme', 'light');

  return (
    <button onClick={() => setTheme(t => t === 'light' ? 'dark' : 'light')}>
      Current theme: {theme}
    </button>
  );
}
```

---

## `useDebounce` — Delay a Value Update

```jsx
import { useState, useEffect } from 'react';

function useDebounce(value, delay = 300) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}

// Usage — only triggers search 300ms after user stops typing
function SearchBox() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 300);

  useEffect(() => {
    if (debouncedQuery) {
      console.log('Searching for:', debouncedQuery);
    }
  }, [debouncedQuery]);

  return (
    <input
      value={query}
      onChange={e => setQuery(e.target.value)}
      placeholder="Search..."
    />
  );
}
```

---

## `useToggle` — Boolean Toggle

```jsx
import { useState, useCallback } from 'react';

function useToggle(initialValue = false) {
  const [value, setValue] = useState(initialValue);
  const toggle = useCallback(() => setValue(v => !v), []);
  const setTrue = useCallback(() => setValue(true), []);
  const setFalse = useCallback(() => setValue(false), []);

  return { value, toggle, setTrue, setFalse };
}

// Usage
function Accordion({ title, children }) {
  const { value: isOpen, toggle } = useToggle(false);

  return (
    <div>
      <button onClick={toggle}>{title} {isOpen ? '▲' : '▼'}</button>
      {isOpen && <div>{children}</div>}
    </div>
  );
}
```

---

## `useMediaQuery` — Responsive Design

```jsx
import { useState, useEffect } from 'react';

function useMediaQuery(query) {
  const [matches, setMatches] = useState(() =>
    window.matchMedia(query).matches
  );

  useEffect(() => {
    const mql = window.matchMedia(query);
    const handler = e => setMatches(e.matches);
    mql.addEventListener('change', handler);
    return () => mql.removeEventListener('change', handler);
  }, [query]);

  return matches;
}

// Usage
function Layout() {
  const isMobile = useMediaQuery('(max-width: 768px)');

  return (
    <div>
      {isMobile ? <MobileNav /> : <DesktopNav />}
    </div>
  );
}
```

---

## Rules of Custom Hooks

1. Name must start with `use` — this is how React identifies hooks
2. Can call other hooks inside (that's the whole point)
3. Follow the rules of hooks — no hooks inside conditions or loops
4. Return whatever makes sense — value, object, array, function, or nothing

---

## Summary

| Concept | Key Point |
|---------|-----------|
| Custom hook | Function starting with `use` that calls other hooks |
| Purpose | Extract and share stateful logic across components |
| Returns anything | Array, object, single value, or nothing |
| Rules | Same rules as regular hooks — top-level calls only |

**Popular custom hook libraries:** `react-use`, `ahooks`, `usehooks-ts`

---

**Previous:** [Suspense & Lazy Loading ←](../20-suspense-and-lazy/README.md) | **Next:** [State Management →](../22-state-management/README.md)
