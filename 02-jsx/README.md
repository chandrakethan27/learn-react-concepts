# 02 — JSX

## What is JSX?

JSX stands for **JavaScript XML**. It lets you write HTML-like syntax directly inside JavaScript.

```jsx
const element = <h1>Hello, React!</h1>;
```

This looks like HTML, but it isn't. It's JavaScript. A tool called **Babel** converts it into regular JavaScript before the browser sees it.

---

## JSX vs Plain JavaScript

The same element written two ways:

```jsx
// With JSX (what you write)
const element = <h1 className="title">Hello</h1>;

// Without JSX (what Babel produces)
const element = React.createElement('h1', { className: 'title' }, 'Hello');
```

JSX is just syntactic sugar — it's much nicer to read and write.

---

## Rules of JSX

### 1. Return a single root element

Every component must return one top-level element. Wrap siblings in a `<div>` or a Fragment `<>`.

```jsx
// Wrong
return (
  <h1>Title</h1>
  <p>Paragraph</p>
);

// Correct — wrapped in a div
return (
  <div>
    <h1>Title</h1>
    <p>Paragraph</p>
  </div>
);

// Correct — wrapped in a Fragment (no extra DOM node)
return (
  <>
    <h1>Title</h1>
    <p>Paragraph</p>
  </>
);
```

### 2. Close every tag

All tags must be closed, including self-closing ones.

```jsx
// Wrong
<input type="text">
<img src="photo.jpg">

// Correct
<input type="text" />
<img src="photo.jpg" />
```

### 3. Use `className`, not `class`

`class` is a reserved word in JavaScript, so JSX uses `className`.

```jsx
<div className="container">...</div>
```

### 4. Use `htmlFor`, not `for`

Same reason — `for` is reserved.

```jsx
<label htmlFor="email">Email</label>
<input id="email" type="email" />
```

### 5. CSS properties use camelCase

```jsx
// Wrong
<div style="background-color: red; font-size: 16px">

// Correct
<div style={{ backgroundColor: 'red', fontSize: '16px' }}>
```

---

## Embedding JavaScript in JSX

Use curly braces `{}` to embed any JavaScript expression inside JSX.

```jsx
const name = 'Alice';
const age = 25;

return (
  <div>
    <h1>Hello, {name}!</h1>
    <p>You are {age} years old.</p>
    <p>Next year you'll be {age + 1}.</p>
    <p>Uppercase: {name.toUpperCase()}</p>
  </div>
);
```

You can embed:
- Variables
- Arithmetic: `{2 + 2}`
- Function calls: `{formatDate(date)}`
- Ternary expressions: `{isLoggedIn ? 'Logout' : 'Login'}`

You **cannot** embed statements like `if`, `for`, or `while` — those go outside the JSX.

---

## JSX is an Expression

JSX can be assigned to variables, passed as arguments, and returned from functions.

```jsx
const greeting = <h1>Hello!</h1>;

function getElement(isAdmin) {
  if (isAdmin) {
    return <h1>Welcome, Admin</h1>;
  }
  return <h1>Welcome, User</h1>;
}
```

---

## Full Example

```jsx
function UserCard() {
  const user = {
    name: 'Alice',
    role: 'Developer',
    avatar: 'https://i.pravatar.cc/100',
  };

  return (
    <div className="card">
      <img src={user.avatar} alt={user.name} />
      <h2>{user.name}</h2>
      <p>{user.role}</p>
      <p>Account active: {true ? 'Yes' : 'No'}</p>
    </div>
  );
}
```

---

## Summary

| JSX Rule | Example |
|----------|---------|
| Single root element | Wrap in `<div>` or `<>` |
| Close all tags | `<input />`, `<br />` |
| `class` → `className` | `<div className="box">` |
| `for` → `htmlFor` | `<label htmlFor="id">` |
| JavaScript in JSX | `{expression}` |
| CSS in JSX | `style={{ camelCase: 'value' }}` |

---

**Previous:** [Introduction ←](../01-introduction/README.md) | **Next:** [Components →](../03-components/README.md)
