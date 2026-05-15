# 06 — Event Handling

## How Events Work in React

React uses **synthetic events** — wrappers around the browser's native events. The API is almost identical to regular DOM events, but normalized to work consistently across all browsers.

Event handlers are passed as props using camelCase:

```jsx
// HTML (native)
<button onclick="handleClick()">Click me</button>

// React (JSX)
<button onClick={handleClick}>Click me</button>
```

Key differences:
- `onclick` → `onClick` (camelCase)
- Pass the **function reference**, not a string
- Don't call the function with `()` — that would call it immediately during render

---

## Defining Event Handlers

### Inline arrow function

```jsx
<button onClick={() => console.log('clicked!')}>Click me</button>
```

### Separate function

```jsx
function handleClick() {
  console.log('clicked!');
}

<button onClick={handleClick}>Click me</button>
```

Both approaches work. Use a separate function when the logic is more than one line.

---

## Common Events

| Event | Trigger | JSX Prop |
|-------|---------|----------|
| Click | User clicks | `onClick` |
| Change | Input value changes | `onChange` |
| Submit | Form is submitted | `onSubmit` |
| Key press | Keyboard key pressed | `onKeyDown`, `onKeyUp` |
| Mouse hover | Mouse enters element | `onMouseEnter`, `onMouseLeave` |
| Focus / Blur | Input gains/loses focus | `onFocus`, `onBlur` |
| Scroll | Page or element scrolled | `onScroll` |

---

## The Event Object

Event handlers receive the event object as their first argument:

```jsx
function handleClick(event) {
  console.log(event.type);        // "click"
  console.log(event.target);      // the DOM element that was clicked
  console.log(event.target.value); // useful for inputs
}

<button onClick={handleClick}>Click me</button>
```

---

## Passing Arguments to Handlers

When you need to pass extra arguments, wrap the handler in an arrow function:

```jsx
function handleDelete(id) {
  console.log('Deleting item', id);
}

// Pass an id alongside the event
<button onClick={() => handleDelete(42)}>Delete</button>

// If you also need the event object
<button onClick={(e) => handleDelete(42, e)}>Delete</button>
```

---

## `onChange` for Inputs

The `onChange` event fires on every keystroke in an input:

```jsx
import { useState } from 'react';

function SearchBox() {
  const [query, setQuery] = useState('');

  return (
    <div>
      <input
        type="text"
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search..."
      />
      <p>You typed: {query}</p>
    </div>
  );
}
```

---

## `onSubmit` for Forms

Always call `e.preventDefault()` to stop the page from reloading:

```jsx
function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');

  function handleSubmit(e) {
    e.preventDefault(); // prevents page reload
    console.log('Logging in with:', email, password);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        value={email}
        onChange={e => setEmail(e.target.value)}
        placeholder="Email"
      />
      <input
        type="password"
        value={password}
        onChange={e => setPassword(e.target.value)}
        placeholder="Password"
      />
      <button type="submit">Log In</button>
    </form>
  );
}
```

---

## Keyboard Events

```jsx
function SearchInput() {
  function handleKeyDown(e) {
    if (e.key === 'Enter') {
      console.log('Search triggered!');
    }
    if (e.key === 'Escape') {
      console.log('Search cancelled!');
    }
  }

  return (
    <input
      type="text"
      onKeyDown={handleKeyDown}
      placeholder="Press Enter to search"
    />
  );
}
```

---

## Event Propagation (Bubbling)

Events bubble up through the DOM. Use `e.stopPropagation()` to prevent this:

```jsx
function Card() {
  return (
    <div onClick={() => console.log('Card clicked')}>
      <p>Card content</p>
      <button
        onClick={(e) => {
          e.stopPropagation(); // prevents 'Card clicked' from firing
          console.log('Button clicked');
        }}
      >
        Click me
      </button>
    </div>
  );
}
```

---

## Full Example — Interactive Like Button

```jsx
import { useState } from 'react';

export default function LikeButton() {
  const [liked, setLiked] = useState(false);
  const [count, setCount] = useState(0);

  function handleClick() {
    if (!liked) {
      setCount(c => c + 1);
    } else {
      setCount(c => c - 1);
    }
    setLiked(prev => !prev);
  }

  return (
    <button
      onClick={handleClick}
      style={{
        backgroundColor: liked ? '#e0245e' : '#fff',
        color: liked ? '#fff' : '#e0245e',
        border: '2px solid #e0245e',
        borderRadius: '20px',
        padding: '8px 16px',
        cursor: 'pointer',
      }}
    >
      {liked ? '❤️ Liked' : '🤍 Like'} · {count}
    </button>
  );
}
```

---

## Summary

| Concept | Key Point |
|---------|-----------|
| camelCase events | `onClick`, `onChange`, `onSubmit` |
| Pass function reference | `onClick={fn}`, not `onClick={fn()}` |
| Event object | First argument to any handler — `(e) => ...` |
| Prevent default | `e.preventDefault()` for forms |
| Stop propagation | `e.stopPropagation()` to stop bubbling |
| Pass arguments | Wrap in arrow: `onClick={() => fn(id)}` |

---

**Previous:** [State ←](../05-state/README.md) | **Next:** [Conditional Rendering →](../07-conditional-rendering/README.md)
