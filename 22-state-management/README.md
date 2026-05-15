# 22 — State Management

## When Do You Need State Management?

React's built-in tools (`useState`, `useReducer`, Context API) handle most state needs. You need external state management when:

- State is shared across many unrelated components
- State updates trigger complex cascading changes
- You need powerful debugging tools (time-travel, action logs)
- The app is large enough that Context becomes a performance concern

---

## The State Management Spectrum

```
useState → useReducer → Context API → Zustand → Redux Toolkit
   ↑                                                    ↑
Simple                                             Complex
```

Start simple. Move right only when you hit real pain.

---

## Option 1: Lifting State Up

Before reaching for a library, try lifting state to the closest common ancestor:

```jsx
function App() {
  const [user, setUser] = useState(null);

  // Pass down to components that need it
  return (
    <>
      <Header user={user} />
      <Main user={user} onLogout={() => setUser(null)} />
    </>
  );
}
```

This solves most cases without any library.

---

## Option 2: Context + useReducer (Built-in)

For medium-complexity global state, combine Context with `useReducer`:

```jsx
import { createContext, useContext, useReducer } from 'react';

// 1. Reducer
function appReducer(state, action) {
  switch (action.type) {
    case 'SET_USER':   return { ...state, user: action.user };
    case 'LOGOUT':     return { ...state, user: null };
    case 'SET_THEME':  return { ...state, theme: action.theme };
    default: return state;
  }
}

// 2. Context
const AppContext = createContext(null);

// 3. Provider
export function AppProvider({ children }) {
  const [state, dispatch] = useReducer(appReducer, {
    user: null,
    theme: 'light',
  });

  return (
    <AppContext.Provider value={{ state, dispatch }}>
      {children}
    </AppContext.Provider>
  );
}

// 4. Custom hook for consumers
export function useApp() {
  return useContext(AppContext);
}

// 5. Usage
function Header() {
  const { state, dispatch } = useApp();
  return (
    <header>
      <span>Hello, {state.user?.name || 'Guest'}</span>
      <button onClick={() => dispatch({ type: 'LOGOUT' })}>Logout</button>
    </header>
  );
}
```

---

## Option 3: Zustand (Lightweight & Modern)

**Zustand** is a minimal state management library with almost no boilerplate.

```bash
npm install zustand
```

```jsx
import { create } from 'zustand';

// 1. Create a store
const useCartStore = create((set) => ({
  items: [],
  addItem: (item) => set(state => ({ items: [...state.items, item] })),
  removeItem: (id) => set(state => ({ items: state.items.filter(i => i.id !== id) })),
  clearCart: () => set({ items: [] }),
}));

// 2. Use it in any component — no Provider needed
function Cart() {
  const { items, removeItem, clearCart } = useCartStore();

  return (
    <div>
      {items.map(item => (
        <div key={item.id}>
          {item.name}
          <button onClick={() => removeItem(item.id)}>Remove</button>
        </div>
      ))}
      <button onClick={clearCart}>Clear</button>
    </div>
  );
}

function AddToCartButton({ product }) {
  const addItem = useCartStore(state => state.addItem);

  return (
    <button onClick={() => addItem(product)}>Add to Cart</button>
  );
}
```

No Provider. No boilerplate. Components subscribe only to the slice they use.

---

## Option 4: Redux Toolkit (Large-Scale Apps)

**Redux Toolkit (RTK)** is the modern way to use Redux — it eliminates most of the old Redux boilerplate.

```bash
npm install @reduxjs/toolkit react-redux
```

### Create a Slice

```jsx
// features/cartSlice.js
import { createSlice } from '@reduxjs/toolkit';

const cartSlice = createSlice({
  name: 'cart',
  initialState: { items: [] },
  reducers: {
    addItem(state, action) {
      state.items.push(action.payload); // RTK uses Immer — safe to "mutate"
    },
    removeItem(state, action) {
      state.items = state.items.filter(item => item.id !== action.payload);
    },
    clearCart(state) {
      state.items = [];
    },
  },
});

export const { addItem, removeItem, clearCart } = cartSlice.actions;
export default cartSlice.reducer;
```

### Create the Store

```jsx
// store.js
import { configureStore } from '@reduxjs/toolkit';
import cartReducer from './features/cartSlice';

export const store = configureStore({
  reducer: {
    cart: cartReducer,
  },
});
```

### Provide the Store

```jsx
// index.jsx
import { Provider } from 'react-redux';
import { store } from './store';

ReactDOM.createRoot(document.getElementById('root')).render(
  <Provider store={store}>
    <App />
  </Provider>
);
```

### Use in Components

```jsx
import { useSelector, useDispatch } from 'react-redux';
import { addItem, removeItem } from './features/cartSlice';

function Cart() {
  const items = useSelector(state => state.cart.items);
  const dispatch = useDispatch();

  return (
    <div>
      {items.map(item => (
        <div key={item.id}>
          {item.name}
          <button onClick={() => dispatch(removeItem(item.id))}>Remove</button>
        </div>
      ))}
    </div>
  );
}
```

---

## Server State: React Query / TanStack Query

Server data (from APIs) is fundamentally different from UI state. Libraries like **TanStack Query** handle it much better than manual `useState` + `useEffect`:

```bash
npm install @tanstack/react-query
```

```jsx
import { useQuery } from '@tanstack/react-query';

function UserList() {
  const { data, isLoading, error } = useQuery({
    queryKey: ['users'],
    queryFn: () => fetch('/api/users').then(res => res.json()),
  });

  if (isLoading) return <p>Loading...</p>;
  if (error) return <p>Error!</p>;

  return (
    <ul>
      {data.map(user => <li key={user.id}>{user.name}</li>)}
    </ul>
  );
}
```

You get caching, refetching, background updates, pagination, and mutations — all out of the box.

---

## Choosing the Right Tool

| Scenario | Recommended Solution |
|----------|---------------------|
| Component-local state | `useState` |
| Multiple related fields | `useReducer` |
| 2-3 components share state | Lift state + props |
| Global UI state (theme, auth) | Context + `useReducer` |
| Complex global state, many components | Zustand |
| Large team, strict architecture | Redux Toolkit |
| Server/API data | TanStack Query |

---

## Summary

Start with the built-in tools and only add a library when you hit real pain. The best state management is the simplest one that solves your problem.

---

**Previous:** [Custom Hooks ←](../21-custom-hooks/README.md)

---

> You've reached the end of the guide! You now have a solid conceptual foundation in React.
> To go further: build projects, read the [official React docs](https://react.dev), and explore the ecosystem.
