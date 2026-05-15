# 04 — Props

## What are Props?

**Props** (short for properties) are how you pass data from a **parent** component to a **child** component.

Think of props like function arguments — the parent calls the component and passes values in, the child receives and uses them.

```jsx
// Parent passes data via props
<UserCard name="Alice" age={25} />

// Child receives data via the props object
function UserCard(props) {
  return (
    <div>
      <h2>{props.name}</h2>
      <p>Age: {props.age}</p>
    </div>
  );
}
```

---

## Destructuring Props (Recommended)

Instead of writing `props.name`, `props.age` everywhere, destructure the props in the function signature:

```jsx
function UserCard({ name, age }) {
  return (
    <div>
      <h2>{name}</h2>
      <p>Age: {age}</p>
    </div>
  );
}
```

Much cleaner. This is the most common style you'll see.

---

## Passing Different Types

You can pass any JavaScript value as a prop.

```jsx
<MyComponent
  text="Hello"              // string
  count={42}                // number (use {} for non-strings)
  isActive={true}           // boolean
  colors={['red', 'blue']}  // array
  user={{ name: 'Alice' }}  // object
  onClick={handleClick}     // function
/>
```

**Important:** Strings can use quotes. Everything else must use `{}`.

```jsx
// These are equivalent
<Button label="Submit" />
<Button label={'Submit'} />

// This is wrong for numbers/booleans
<Button count="5" />     // passes the string "5", not the number 5
<Button count={5} />     // correct — passes the number 5
```

---

## Boolean Shorthand

When a prop's value is `true`, you can omit the value:

```jsx
// These are identical
<Button disabled={true} />
<Button disabled />
```

---

## Default Props

Use default parameter values to handle missing props:

```jsx
function Button({ label = 'Click me', color = 'blue' }) {
  return (
    <button style={{ backgroundColor: color }}>
      {label}
    </button>
  );
}

// Works with no props
<Button />

// Works with some props
<Button label="Submit" />

// Works with all props
<Button label="Delete" color="red" />
```

---

## Props are Read-Only

**A child component can never modify its own props.** This is a core rule in React.

```jsx
function Counter({ count }) {
  // Wrong — never mutate props
  count = count + 1; // This breaks React's data flow

  return <p>{count}</p>;
}
```

If you need to change data, use **state** (next topic).

---

## Passing Children with `children` Prop

Any content between opening and closing tags becomes the `children` prop:

```jsx
function Card({ children }) {
  return (
    <div className="card">
      {children}
    </div>
  );
}

// Usage
<Card>
  <h2>Title</h2>
  <p>Some content here.</p>
</Card>
```

This is how you build wrapper/layout components.

---

## Spreading Props

If you have a props object, you can spread it:

```jsx
const buttonProps = {
  label: 'Submit',
  color: 'green',
  size: 'large',
};

<Button {...buttonProps} />

// Same as
<Button label="Submit" color="green" size="large" />
```

---

## Full Example — Reusable Card

```jsx
function ProfileCard({ name, role, bio, avatarUrl }) {
  return (
    <div style={{ border: '1px solid #ccc', borderRadius: '8px', padding: '16px', width: '250px' }}>
      <img
        src={avatarUrl}
        alt={name}
        style={{ width: '60px', borderRadius: '50%' }}
      />
      <h2 style={{ margin: '8px 0 4px' }}>{name}</h2>
      <p style={{ color: '#888', margin: '0 0 8px' }}>{role}</p>
      <p>{bio}</p>
    </div>
  );
}

export default function App() {
  return (
    <div style={{ display: 'flex', gap: '16px', padding: '24px' }}>
      <ProfileCard
        name="Alice"
        role="Frontend Developer"
        bio="Loves building UIs with React."
        avatarUrl="https://i.pravatar.cc/60?img=1"
      />
      <ProfileCard
        name="Bob"
        role="Backend Engineer"
        bio="PostgreSQL and Go enthusiast."
        avatarUrl="https://i.pravatar.cc/60?img=2"
      />
    </div>
  );
}
```

---

## Summary

| Concept | Key Point |
|---------|-----------|
| Props | Data passed from parent to child |
| Destructuring | `function Foo({ name })` instead of `props.name` |
| Read-only | Never modify props in the child |
| `children` | Content between component tags |
| Default values | `function Foo({ name = 'default' })` |
| Data flow | Always parent → child (one direction) |

---

**Previous:** [Components ←](../03-components/README.md) | **Next:** [State →](../05-state/README.md)
