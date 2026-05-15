# 12 — Context API

## The Problem: Prop Drilling

When data needs to pass through many levels of components, you end up passing props through components that don't even use them. This is called **prop drilling**.

```
App (has user data)
└── Layout
    └── Sidebar
        └── UserAvatar  ← needs user data
```

Every level must accept and forward `user` as a prop — even `Layout` and `Sidebar` which don't use it.

---

## The Solution: Context

**Context** lets you share data globally across a component tree without passing props through every level.

---

## Three Steps to Use Context

### Step 1: Create the Context

```jsx
import { createContext } from 'react';

export const UserContext = createContext(null);
//                                       ^ default value (used when no Provider is above)
```

### Step 2: Provide the Context

Wrap the part of your app that needs access to the data. Any component inside the Provider can read the value.

```jsx
function App() {
  const [user, setUser] = useState({ name: 'Alice', role: 'admin' });

  return (
    <UserContext.Provider value={user}>
      <Layout />
    </UserContext.Provider>
  );
}
```

### Step 3: Consume the Context

Use `useContext` to read the value — anywhere inside the Provider, no matter how deep.

```jsx
import { useContext } from 'react';
import { UserContext } from './UserContext';

function UserAvatar() {
  const user = useContext(UserContext);
  return <span>Hello, {user.name}!</span>;
}
```

No props needed through `Layout` or `Sidebar`.

---

## Full Example — Theme Toggle

```jsx
import { createContext, useContext, useState } from 'react';

// 1. Create context
const ThemeContext = createContext('light');

// 2. Custom hook for convenience (optional but recommended)
function useTheme() {
  return useContext(ThemeContext);
}

// 3. Consumers — don't need to receive theme as a prop
function Header() {
  const theme = useTheme();
  return (
    <header style={{
      backgroundColor: theme === 'dark' ? '#222' : '#f0f0f0',
      color: theme === 'dark' ? '#fff' : '#000',
      padding: '16px',
    }}>
      Site Header
    </header>
  );
}

function Content() {
  const theme = useTheme();
  return (
    <main style={{
      backgroundColor: theme === 'dark' ? '#333' : '#fff',
      color: theme === 'dark' ? '#eee' : '#333',
      padding: '24px',
    }}>
      <p>Main content area</p>
    </main>
  );
}

// 4. Provider lives at the top
export default function App() {
  const [theme, setTheme] = useState('light');

  function toggleTheme() {
    setTheme(prev => prev === 'light' ? 'dark' : 'light');
  }

  return (
    <ThemeContext.Provider value={theme}>
      <button onClick={toggleTheme}>Toggle Theme (Current: {theme})</button>
      <Header />
      <Content />
    </ThemeContext.Provider>
  );
}
```

---

## Passing Both Value and Updater

Often you want to provide both the state and the function to change it:

```jsx
const AuthContext = createContext(null);

function AuthProvider({ children }) {
  const [user, setUser] = useState(null);

  function login(userData) { setUser(userData); }
  function logout() { setUser(null); }

  return (
    <AuthContext.Provider value={{ user, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

function useAuth() {
  return useContext(AuthContext);
}

// Usage inside any component:
function LoginButton() {
  const { login } = useAuth();
  return <button onClick={() => login({ name: 'Alice' })}>Log In</button>;
}

function LogoutButton() {
  const { logout } = useAuth();
  return <button onClick={logout}>Log Out</button>;
}

function Profile() {
  const { user } = useAuth();
  if (!user) return <p>Not logged in</p>;
  return <p>Welcome, {user.name}!</p>;
}
```

---

## Multiple Contexts

You can have as many contexts as you need:

```jsx
<ThemeContext.Provider value={theme}>
  <AuthContext.Provider value={{ user, login, logout }}>
    <LanguageContext.Provider value={lang}>
      <App />
    </LanguageContext.Provider>
  </AuthContext.Provider>
</ThemeContext.Provider>
```

---

## When to Use Context (and When Not to)

**Good for Context:**
- Authentication state (current user)
- Theme (dark/light mode)
- Language / locale
- Feature flags

**Avoid for:**
- Frequently changing data (e.g., a counter that updates every second) — use state closer to where it's needed
- Very local state — Context is overkill if only 1-2 components need the data

---

## Context vs Prop Drilling vs State Management

| Scenario | Solution |
|----------|---------|
| Data shared between 2-3 nearby components | Lift state up + props |
| Data shared deep in the tree (user, theme) | Context |
| Complex global state, frequent updates | Redux / Zustand |

---

## Summary

| Step | What to do |
|------|-----------|
| `createContext(default)` | Create the context object |
| `<Context.Provider value={...}>` | Wrap components that need access |
| `useContext(Context)` | Read the value anywhere inside the Provider |
| Custom `useXxx()` hook | Wrap `useContext` for a cleaner API |

---

**Previous:** [Hooks ←](../11-hooks/README.md) | **Next:** [React Router →](../13-react-router/README.md)
