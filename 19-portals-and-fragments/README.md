# 19 — Portals & Fragments

---

# Part 1: Portals

## What is a Portal?

Normally, every component you render ends up inside the `<div id="root">` in your HTML. A **Portal** lets you render a component into a **different DOM node** — while still being part of the React component tree.

```jsx
import { createPortal } from 'react-dom';

createPortal(children, domNode)
```

---

## Why Portals?

Some UI elements need to visually "escape" their parent:

- **Modals / Dialogs** — should render on top of everything, not clipped by `overflow: hidden` parents
- **Tooltips** — need to appear above other elements
- **Notifications / Toasts** — should render at the top level of the document

Without portals, a modal inside a `overflow: hidden` container gets clipped.

---

## Basic Modal with Portal

**Step 1: Add a second div to `public/index.html`**

```html
<body>
  <div id="root"></div>
  <div id="modal-root"></div>  <!-- portals render here -->
</body>
```

**Step 2: Create the Portal**

```jsx
import { createPortal } from 'react-dom';

function Modal({ isOpen, onClose, children }) {
  if (!isOpen) return null;

  return createPortal(
    <div
      style={{
        position: 'fixed',
        top: 0, left: 0, right: 0, bottom: 0,
        backgroundColor: 'rgba(0,0,0,0.5)',
        display: 'flex',
        alignItems: 'center',
        justifyContent: 'center',
        zIndex: 1000,
      }}
      onClick={onClose}
    >
      <div
        style={{ background: '#fff', padding: '32px', borderRadius: '8px', minWidth: '300px' }}
        onClick={e => e.stopPropagation()}
      >
        {children}
        <button onClick={onClose} style={{ marginTop: '16px' }}>Close</button>
      </div>
    </div>,
    document.getElementById('modal-root')  // render into this DOM node
  );
}

export default function App() {
  const [open, setOpen] = useState(false);

  return (
    <div>
      <button onClick={() => setOpen(true)}>Open Modal</button>

      <Modal isOpen={open} onClose={() => setOpen(false)}>
        <h2>Hello from a Portal!</h2>
        <p>This renders in #modal-root, not #root.</p>
      </Modal>
    </div>
  );
}
```

---

## Event Bubbling Still Works

Even though the portal renders in a different DOM node, events bubble up through the React component tree (not the DOM tree). This means `onClick` on a parent of the portal component still fires.

```jsx
function Parent() {
  function handleClick() {
    console.log('Parent clicked'); // This fires even when clicking inside the portal
  }

  return (
    <div onClick={handleClick}>
      <Modal isOpen={true} />
    </div>
  );
}
```

---

---

# Part 2: Fragments

## What is a Fragment?

A **Fragment** lets you group multiple elements without adding an extra DOM node.

**The problem:** JSX requires a single root element, so people often add a wrapper `<div>`:

```jsx
// The wrapper div is unnecessary — it pollutes the DOM
function Row() {
  return (
    <div>
      <td>Name</td>
      <td>Age</td>
    </div>
  );
}
```

This breaks the table structure — `<td>` inside a `<div>` is invalid HTML.

---

## Fragment Syntax

### Short syntax `<>...</>` (most common)

```jsx
function Row() {
  return (
    <>
      <td>Name</td>
      <td>Age</td>
    </>
  );
}
```

No extra DOM node. Clean HTML. This is the syntax you'll use most.

### Long syntax `<Fragment>...</Fragment>` (needed for keys)

```jsx
import { Fragment } from 'react';

function List({ items }) {
  return (
    <dl>
      {items.map(item => (
        <Fragment key={item.id}>  {/* key prop requires the long form */}
          <dt>{item.term}</dt>
          <dd>{item.description}</dd>
        </Fragment>
      ))}
    </dl>
  );
}
```

The short syntax `<>` doesn't support the `key` prop — use `<Fragment key={...}>` when you need it in a list.

---

## Real-World Use Cases for Fragments

**Table rows:**
```jsx
function TableRow({ name, age }) {
  return (
    <>
      <td>{name}</td>
      <td>{age}</td>
    </>
  );
}

<table>
  <tbody>
    <tr><TableRow name="Alice" age={25} /></tr>
    <tr><TableRow name="Bob" age={30} /></tr>
  </tbody>
</table>
```

**Multiple adjacent elements from a component:**
```jsx
function LabeledInput({ label, id }) {
  return (
    <>
      <label htmlFor={id}>{label}</label>
      <input id={id} type="text" />
    </>
  );
}
```

---

## Summary

### Portals

| Concept | Key Point |
|---------|-----------|
| `createPortal(jsx, domNode)` | Renders JSX into a different DOM node |
| Use cases | Modals, tooltips, notifications |
| Events | Still bubble through the React tree, not DOM tree |

### Fragments

| Concept | Key Point |
|---------|-----------|
| `<>...</>` | Group elements with no extra DOM node |
| `<Fragment key={id}>` | Use long form when you need a `key` |
| Use case | Tables, adjacent elements, avoiding wrapper divs |

---

**Previous:** [Error Boundaries ←](../18-error-boundaries/README.md) | **Next:** [Suspense & Lazy Loading →](../20-suspense-and-lazy/README.md)
