# 01 — Introduction to React

## What is React?

React is a JavaScript **library** for building user interfaces. It was created by Facebook (Meta) and released in 2013.

The key idea: instead of writing HTML directly and manipulating it yourself, you describe **what your UI should look like**, and React figures out the most efficient way to update the browser.

---

## Why React?

Before React, updating a webpage meant using JavaScript to find DOM elements and manually change them:

```js
// Old way — direct DOM manipulation
document.getElementById('count').innerText = newCount;
document.getElementById('btn').style.color = 'red';
```

This gets messy fast. React replaces this with a simpler mental model:

> **"Tell React what the UI should look like, and it handles the rest."**

---

## The Core Idea: UI = f(state)

Your entire UI is just a **function of your data** (called "state").

```
UI = f(state)
```

When your data changes, React re-runs the function and updates only the parts of the page that changed. This process is called **reconciliation**.

---

## Virtual DOM

React keeps a lightweight copy of the browser's DOM in memory — the **Virtual DOM**.

When something changes:
1. React creates a new Virtual DOM snapshot.
2. It compares it to the previous snapshot (called **diffing**).
3. It calculates the minimum number of changes needed.
4. It applies only those changes to the real browser DOM.

This makes React very fast compared to re-rendering the whole page.

---

## React is Component-Based

React breaks your UI into small, reusable pieces called **components**.

Think of a webpage like a set of LEGO bricks:

```
App
├── Header
│   ├── Logo
│   └── NavBar
├── Main
│   ├── ProductCard
│   ├── ProductCard
│   └── ProductCard
└── Footer
```

Each component manages its own logic and appearance. You compose them together to build complex UIs.

---

## What React is NOT

- **Not a framework** — it handles only the UI layer. For routing, data fetching, etc., you use additional libraries.
- **Not a replacement for JavaScript** — you still write regular JavaScript alongside React.
- **Not magic** — it's just functions that return HTML-like descriptions.

---

## Your First React Element

At its core, React is this simple:

```jsx
// This is a React element
const element = <h1>Hello, World!</h1>;

// React renders it into the browser
ReactDOM.createRoot(document.getElementById('root')).render(element);
```

The `<h1>Hello, World!</h1>` syntax is called **JSX** — we cover that in the next topic.

---

## Summary

| Concept | Plain English |
|---------|--------------|
| React | Library for building UIs with JavaScript |
| Component | A reusable piece of UI |
| Virtual DOM | React's fast copy of the real DOM |
| Reconciliation | React's process of updating only what changed |
| State | The data that drives your UI |

---

**Next:** [JSX →](../02-jsx/README.md)
