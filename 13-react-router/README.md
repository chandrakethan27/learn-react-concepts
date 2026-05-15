# 13 — React Router

## What is React Router?

React Router is the standard library for **client-side navigation** in React apps. Instead of the browser fetching a new HTML page on every click, React Router renders different components based on the current URL — all without a page reload.

Install it:
```bash
npm install react-router-dom
```

---

## Basic Setup (v6+)

```jsx
import { BrowserRouter, Routes, Route, Link } from 'react-router-dom';

function Home() { return <h1>Home</h1>; }
function About() { return <h1>About</h1>; }
function Contact() { return <h1>Contact</h1>; }

export default function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link> |
        <Link to="/about">About</Link> |
        <Link to="/contact">Contact</Link>
      </nav>

      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/contact" element={<Contact />} />
      </Routes>
    </BrowserRouter>
  );
}
```

- `<BrowserRouter>` — Wraps your app and enables routing
- `<Routes>` — Container for all route definitions
- `<Route>` — Maps a URL path to a component
- `<Link>` — Renders an anchor tag that navigates without a page reload

---

## `Link` vs `NavLink`

`NavLink` automatically adds an `active` class (or style) when its route is active:

```jsx
<NavLink
  to="/about"
  style={({ isActive }) => ({ color: isActive ? 'red' : 'inherit' })}
>
  About
</NavLink>
```

Use `NavLink` for navigation menus. Use `Link` for plain links.

---

## URL Parameters

Capture dynamic values from the URL using `:paramName`:

```jsx
// Route definition
<Route path="/users/:userId" element={<UserDetail />} />

// Component — read the param with useParams()
import { useParams } from 'react-router-dom';

function UserDetail() {
  const { userId } = useParams();
  return <h1>User Profile: {userId}</h1>;
}

// Link to it
<Link to="/users/42">View User 42</Link>
```

---

## Query Parameters

Read `?key=value` search params with `useSearchParams`:

```jsx
import { useSearchParams } from 'react-router-dom';

function ProductList() {
  const [searchParams, setSearchParams] = useSearchParams();
  const category = searchParams.get('category') || 'all';

  return (
    <div>
      <p>Showing category: {category}</p>
      <button onClick={() => setSearchParams({ category: 'electronics' })}>
        Electronics
      </button>
      <button onClick={() => setSearchParams({ category: 'clothing' })}>
        Clothing
      </button>
    </div>
  );
}

// URL: /products?category=electronics
```

---

## Nested Routes

Routes can be nested inside each other:

```jsx
<Routes>
  <Route path="/dashboard" element={<Dashboard />}>
    <Route path="profile" element={<Profile />} />
    <Route path="settings" element={<Settings />} />
  </Route>
</Routes>
```

The parent component (`Dashboard`) uses `<Outlet />` to render the child route:

```jsx
import { Outlet, Link } from 'react-router-dom';

function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>
      <nav>
        <Link to="profile">Profile</Link> |
        <Link to="settings">Settings</Link>
      </nav>
      <Outlet /> {/* Child route renders here */}
    </div>
  );
}
```

---

## 404 — Catch-All Route

```jsx
<Routes>
  <Route path="/" element={<Home />} />
  <Route path="/about" element={<About />} />
  <Route path="*" element={<NotFound />} /> {/* matches everything else */}
</Routes>
```

---

## Programmatic Navigation

Use `useNavigate` to navigate from code (e.g., after form submission):

```jsx
import { useNavigate } from 'react-router-dom';

function LoginForm() {
  const navigate = useNavigate();

  function handleSubmit(e) {
    e.preventDefault();
    // ... login logic ...
    navigate('/dashboard');           // go to dashboard
    navigate(-1);                     // go back
    navigate('/login', { replace: true }); // replace current history entry
  }

  return <form onSubmit={handleSubmit}>...</form>;
}
```

---

## Reading Current Location

```jsx
import { useLocation } from 'react-router-dom';

function CurrentPath() {
  const location = useLocation();
  return <p>Current path: {location.pathname}</p>;
}
```

---

## Protected Routes

A common pattern — redirect unauthenticated users:

```jsx
function ProtectedRoute({ children }) {
  const { user } = useAuth();
  const navigate = useNavigate();

  useEffect(() => {
    if (!user) navigate('/login');
  }, [user, navigate]);

  if (!user) return null;
  return children;
}

// Usage
<Route path="/dashboard" element={
  <ProtectedRoute>
    <Dashboard />
  </ProtectedRoute>
} />
```

---

## Summary

| API | Purpose |
|-----|---------|
| `<BrowserRouter>` | Enables routing in the app |
| `<Routes>` / `<Route>` | Defines URL → component mappings |
| `<Link to="/">` | Navigate without page reload |
| `<NavLink>` | Link with active-state styling |
| `<Outlet>` | Renders nested child routes |
| `useParams()` | Read URL parameters (`:id`) |
| `useSearchParams()` | Read/set query string (`?key=val`) |
| `useNavigate()` | Navigate programmatically |
| `useLocation()` | Read the current URL |

---

**Previous:** [Context API ←](../12-context-api/README.md) | **Next:** [Performance →](../14-performance/README.md)
