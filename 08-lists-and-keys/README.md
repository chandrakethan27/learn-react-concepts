# 08 — Lists and Keys

## Rendering Lists

To render a list of items in React, use JavaScript's `.map()` method to transform an array into an array of JSX elements.

```jsx
const fruits = ['Apple', 'Banana', 'Cherry'];

function FruitList() {
  return (
    <ul>
      {fruits.map(fruit => (
        <li>{fruit}</li>
      ))}
    </ul>
  );
}
```

This works — but React will warn you about a missing `key` prop.

---

## What is a Key?

A **key** is a special prop that helps React identify which items in a list have changed, been added, or been removed.

```jsx
function FruitList() {
  return (
    <ul>
      {fruits.map((fruit, index) => (
        <li key={index}>{fruit}</li>
      ))}
    </ul>
  );
}
```

Without keys, when the list changes React has to re-render the entire list. With keys, it only updates the items that actually changed — much faster.

---

## Best Keys: Unique IDs

Using the array index as a key works, but it's not ideal when the list can be reordered, filtered, or items deleted. **Use a stable unique ID from your data whenever possible.**

```jsx
const users = [
  { id: 'u1', name: 'Alice' },
  { id: 'u2', name: 'Bob' },
  { id: 'u3', name: 'Charlie' },
];

function UserList() {
  return (
    <ul>
      {users.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

### When index keys are OK

Using index as key is acceptable only when:
- The list never reorders
- Items are never inserted in the middle
- The list never filters

---

## Keys Must Be Unique Among Siblings

Keys only need to be unique within their list — not globally:

```jsx
// Fine — each list has its own scope
const listA = ['a1', 'a2'];
const listB = ['b1', 'b2'];

listA.map(item => <li key={item}>{item}</li>);
listB.map(item => <li key={item}>{item}</li>);
```

---

## Keys Don't Get Passed to the Component

If you need the `id` inside the component, pass it as a separate prop:

```jsx
function UserCard({ id, name }) {
  // 'id' received here — 'key' is NOT accessible
  return <div>{name}</div>;
}

{users.map(user => (
  <UserCard key={user.id} id={user.id} name={user.name} />
))}
```

---

## Filtering and Sorting Lists

You can chain `.filter()` and `.sort()` before `.map()`:

```jsx
function ActiveUserList({ users }) {
  return (
    <ul>
      {users
        .filter(user => user.isActive)
        .sort((a, b) => a.name.localeCompare(b.name))
        .map(user => (
          <li key={user.id}>{user.name}</li>
        ))}
    </ul>
  );
}
```

---

## Rendering a Component for Each Item

```jsx
function ProductCard({ name, price }) {
  return (
    <div style={{ border: '1px solid #ccc', padding: '8px', margin: '8px' }}>
      <h3>{name}</h3>
      <p>${price}</p>
    </div>
  );
}

const products = [
  { id: 1, name: 'Headphones', price: 99 },
  { id: 2, name: 'Keyboard', price: 49 },
  { id: 3, name: 'Mouse', price: 29 },
];

function ProductGrid() {
  return (
    <div>
      {products.map(product => (
        <ProductCard key={product.id} name={product.name} price={product.price} />
      ))}
    </div>
  );
}
```

---

## Full Example — Todo List with Add and Delete

```jsx
import { useState } from 'react';

let nextId = 1;

export default function TodoApp() {
  const [todos, setTodos] = useState([
    { id: nextId++, text: 'Buy groceries' },
    { id: nextId++, text: 'Walk the dog' },
  ]);
  const [input, setInput] = useState('');

  function addTodo() {
    if (!input.trim()) return;
    setTodos(prev => [...prev, { id: nextId++, text: input }]);
    setInput('');
  }

  function deleteTodo(id) {
    setTodos(prev => prev.filter(todo => todo.id !== id));
  }

  return (
    <div>
      <h2>Todos ({todos.length})</h2>

      <input
        value={input}
        onChange={e => setInput(e.target.value)}
        onKeyDown={e => e.key === 'Enter' && addTodo()}
        placeholder="Add a todo..."
      />
      <button onClick={addTodo}>Add</button>

      <ul>
        {todos.map(todo => (
          <li key={todo.id}>
            {todo.text}
            <button onClick={() => deleteTodo(todo.id)} style={{ marginLeft: '8px' }}>
              Delete
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

---

## Summary

| Concept | Key Point |
|---------|-----------|
| `.map()` | Converts an array to an array of JSX |
| `key` prop | Required on list items — helps React track changes |
| Best key | Unique stable ID from data (`user.id`) |
| Index key | OK only for static, never-reordered lists |
| Keys are internal | Not passed as a prop to the component |

---

**Previous:** [Conditional Rendering ←](../07-conditional-rendering/README.md) | **Next:** [Forms →](../09-forms/README.md)
