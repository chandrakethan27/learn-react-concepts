# 09 — Forms

## Controlled vs Uncontrolled Inputs

React has two ways to handle form inputs:

| Type | State managed by | How |
|------|-----------------|-----|
| **Controlled** | React (`useState`) | `value` prop + `onChange` |
| **Uncontrolled** | The DOM itself | `ref` to read value on submit |

**Always prefer controlled inputs** — they give React full control of the form and make it easy to validate, reset, and derive values.

---

## Controlled Input

The key pattern: bind `value` to state and update state on `onChange`.

```jsx
import { useState } from 'react';

function NameInput() {
  const [name, setName] = useState('');

  return (
    <input
      type="text"
      value={name}
      onChange={(e) => setName(e.target.value)}
      placeholder="Enter your name"
    />
  );
}
```

React drives the input. The user's typing triggers `onChange`, which updates state, which re-renders the input with the new value. This is a controlled loop.

---

## Text, Email, Password, Number

```jsx
function SignupForm() {
  const [form, setForm] = useState({
    username: '',
    email: '',
    password: '',
    age: '',
  });

  function handleChange(e) {
    const { name, value } = e.target;
    setForm(prev => ({ ...prev, [name]: value }));
  }

  return (
    <form>
      <input name="username" type="text"     value={form.username} onChange={handleChange} placeholder="Username" />
      <input name="email"    type="email"    value={form.email}    onChange={handleChange} placeholder="Email" />
      <input name="password" type="password" value={form.password} onChange={handleChange} placeholder="Password" />
      <input name="age"      type="number"   value={form.age}      onChange={handleChange} placeholder="Age" />
    </form>
  );
}
```

The `name` attribute on each input matches the state key — so one handler manages all fields.

---

## Textarea

```jsx
const [bio, setBio] = useState('');

<textarea
  value={bio}
  onChange={e => setBio(e.target.value)}
  rows={4}
  placeholder="Tell us about yourself"
/>
```

Unlike HTML, the value is set via the `value` prop, not as children.

---

## Select (Dropdown)

```jsx
const [country, setCountry] = useState('us');

<select value={country} onChange={e => setCountry(e.target.value)}>
  <option value="us">United States</option>
  <option value="uk">United Kingdom</option>
  <option value="ca">Canada</option>
</select>
```

---

## Checkbox

```jsx
const [agreed, setAgreed] = useState(false);

<label>
  <input
    type="checkbox"
    checked={agreed}
    onChange={e => setAgreed(e.target.checked)}
  />
  I agree to the terms
</label>
```

Use `checked` (not `value`) and `e.target.checked` (not `e.target.value`).

---

## Radio Buttons

```jsx
const [plan, setPlan] = useState('free');

{['free', 'pro', 'enterprise'].map(option => (
  <label key={option}>
    <input
      type="radio"
      value={option}
      checked={plan === option}
      onChange={e => setPlan(e.target.value)}
    />
    {option}
  </label>
))}
```

---

## Form Submission

Always call `e.preventDefault()` to stop the browser from reloading the page:

```jsx
function ContactForm() {
  const [form, setForm] = useState({ name: '', message: '' });

  function handleChange(e) {
    setForm(prev => ({ ...prev, [e.target.name]: e.target.value }));
  }

  function handleSubmit(e) {
    e.preventDefault();
    console.log('Submitting:', form);
    // send to API here
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="name" value={form.name} onChange={handleChange} placeholder="Name" />
      <textarea name="message" value={form.message} onChange={handleChange} placeholder="Message" />
      <button type="submit">Send</button>
    </form>
  );
}
```

---

## Validation

```jsx
function LoginForm() {
  const [email, setEmail] = useState('');
  const [error, setError] = useState('');

  function handleSubmit(e) {
    e.preventDefault();

    if (!email.includes('@')) {
      setError('Please enter a valid email.');
      return;
    }

    setError('');
    console.log('Valid! Submitting...');
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        value={email}
        onChange={e => setEmail(e.target.value)}
        placeholder="Email"
      />
      {error && <p style={{ color: 'red' }}>{error}</p>}
      <button type="submit">Submit</button>
    </form>
  );
}
```

---

## Resetting a Form

Set each field back to its initial value:

```jsx
function resetForm() {
  setForm({ name: '', email: '', message: '' });
}

<button type="button" onClick={resetForm}>Reset</button>
```

---

## Full Example — Complete Registration Form

```jsx
import { useState } from 'react';

export default function RegistrationForm() {
  const [form, setForm] = useState({
    name: '', email: '', password: '', role: 'user', newsletter: false,
  });
  const [errors, setErrors] = useState({});
  const [submitted, setSubmitted] = useState(false);

  function handleChange(e) {
    const { name, value, type, checked } = e.target;
    setForm(prev => ({ ...prev, [name]: type === 'checkbox' ? checked : value }));
  }

  function validate() {
    const errs = {};
    if (!form.name.trim()) errs.name = 'Name is required.';
    if (!form.email.includes('@')) errs.email = 'Valid email required.';
    if (form.password.length < 6) errs.password = 'Password must be 6+ characters.';
    return errs;
  }

  function handleSubmit(e) {
    e.preventDefault();
    const errs = validate();
    if (Object.keys(errs).length > 0) {
      setErrors(errs);
      return;
    }
    setErrors({});
    setSubmitted(true);
  }

  if (submitted) return <h2>Registration complete!</h2>;

  return (
    <form onSubmit={handleSubmit} style={{ display: 'flex', flexDirection: 'column', gap: '12px', maxWidth: '360px' }}>
      <input name="name"     type="text"     value={form.name}     onChange={handleChange} placeholder="Full Name" />
      {errors.name && <p style={{ color: 'red' }}>{errors.name}</p>}

      <input name="email"    type="email"    value={form.email}    onChange={handleChange} placeholder="Email" />
      {errors.email && <p style={{ color: 'red' }}>{errors.email}</p>}

      <input name="password" type="password" value={form.password} onChange={handleChange} placeholder="Password" />
      {errors.password && <p style={{ color: 'red' }}>{errors.password}</p>}

      <select name="role" value={form.role} onChange={handleChange}>
        <option value="user">User</option>
        <option value="editor">Editor</option>
        <option value="admin">Admin</option>
      </select>

      <label>
        <input name="newsletter" type="checkbox" checked={form.newsletter} onChange={handleChange} />
        {' '}Subscribe to newsletter
      </label>

      <button type="submit">Register</button>
    </form>
  );
}
```

---

## Summary

| Input Type | Prop to bind | Event value |
|------------|-------------|-------------|
| text, email, password | `value` | `e.target.value` |
| number | `value` | `e.target.value` (string!) |
| textarea | `value` | `e.target.value` |
| select | `value` | `e.target.value` |
| checkbox | `checked` | `e.target.checked` |
| radio | `checked` | `e.target.value` |

---

**Previous:** [Lists and Keys ←](../08-lists-and-keys/README.md) | **Next:** [useEffect →](../10-useEffect/README.md)
