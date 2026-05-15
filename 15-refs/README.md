# 15 — Refs

## What is a Ref?

A **ref** is a way to hold a mutable value that:
- Persists across renders (doesn't reset when the component re-renders)
- Doesn't trigger a re-render when it changes

The most common use of refs is to access DOM elements directly.

```jsx
import { useRef } from 'react';

const myRef = useRef(initialValue);
// myRef.current === initialValue
```

---

## Accessing DOM Elements

The most common use: attach a ref to a DOM element to read or manipulate it directly.

```jsx
import { useRef } from 'react';

function TextInput() {
  const inputRef = useRef(null);

  function handleFocus() {
    inputRef.current.focus();
  }

  function handleClear() {
    inputRef.current.value = '';
    inputRef.current.focus();
  }

  return (
    <div>
      <input ref={inputRef} type="text" placeholder="Type here" />
      <button onClick={handleFocus}>Focus</button>
      <button onClick={handleClear}>Clear</button>
    </div>
  );
}
```

---

## Reading Input Without Controlled State

For simple cases where you only need the value on submit (not on every keystroke), refs can replace controlled inputs:

```jsx
function SimpleForm() {
  const nameRef = useRef(null);
  const emailRef = useRef(null);

  function handleSubmit(e) {
    e.preventDefault();
    console.log(nameRef.current.value);
    console.log(emailRef.current.value);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input ref={nameRef} type="text" placeholder="Name" />
      <input ref={emailRef} type="email" placeholder="Email" />
      <button type="submit">Submit</button>
    </form>
  );
}
```

This is called an **uncontrolled component**. Prefer controlled inputs for forms with validation.

---

## Storing Mutable Values

Refs are perfect for storing values that you want to persist across renders without triggering re-renders — like timer IDs, previous values, or counters.

```jsx
function Stopwatch() {
  const [time, setTime] = useState(0);
  const intervalRef = useRef(null);

  function start() {
    if (intervalRef.current) return; // already running
    intervalRef.current = setInterval(() => {
      setTime(t => t + 1);
    }, 1000);
  }

  function stop() {
    clearInterval(intervalRef.current);
    intervalRef.current = null;
  }

  function reset() {
    stop();
    setTime(0);
  }

  return (
    <div>
      <p>{time}s</p>
      <button onClick={start}>Start</button>
      <button onClick={stop}>Stop</button>
      <button onClick={reset}>Reset</button>
    </div>
  );
}
```

---

## `forwardRef` — Passing Refs to Child Components

By default, you can't pass a `ref` to a custom component. Use `forwardRef` to let a parent access a DOM element inside a child component.

```jsx
import { forwardRef } from 'react';

// Wrap the child with forwardRef
const FancyInput = forwardRef(function FancyInput(props, ref) {
  return (
    <input
      ref={ref}
      style={{ border: '2px solid blue', borderRadius: '4px', padding: '8px' }}
      {...props}
    />
  );
});

// Parent can now get a ref to the underlying DOM input
function App() {
  const inputRef = useRef(null);

  return (
    <div>
      <FancyInput ref={inputRef} placeholder="Fancy input" />
      <button onClick={() => inputRef.current.focus()}>Focus</button>
    </div>
  );
}
```

---

## `useImperativeHandle` — Control What the Ref Exposes

Combined with `forwardRef`, `useImperativeHandle` lets you customize what the parent can do with the ref:

```jsx
import { forwardRef, useImperativeHandle, useRef } from 'react';

const VideoPlayer = forwardRef(function VideoPlayer(props, ref) {
  const videoRef = useRef(null);

  // Only expose play and pause — not the full DOM element
  useImperativeHandle(ref, () => ({
    play: () => videoRef.current.play(),
    pause: () => videoRef.current.pause(),
  }));

  return <video ref={videoRef} src={props.src} />;
});

function App() {
  const playerRef = useRef(null);

  return (
    <>
      <VideoPlayer ref={playerRef} src="/movie.mp4" />
      <button onClick={() => playerRef.current.play()}>Play</button>
      <button onClick={() => playerRef.current.pause()}>Pause</button>
    </>
  );
}
```

---

## Ref vs State

| | `useRef` | `useState` |
|-|----------|-----------|
| Triggers re-render? | No | Yes |
| Persists across renders? | Yes | Yes |
| When to use | DOM access, timers, previous values | Any value that should update the UI |

---

## Summary

| Concept | Key Point |
|---------|-----------|
| `useRef(initial)` | Returns `{ current: initial }` |
| DOM refs | Attach to elements: `<input ref={myRef} />` |
| Mutable storage | Change `ref.current` without triggering re-render |
| `forwardRef` | Let parents pass refs to child DOM elements |
| `useImperativeHandle` | Control what the ref exposes to the parent |

---

**Previous:** [Performance ←](../14-performance/README.md) | **Next:** [Higher-Order Components →](../16-higher-order-components/README.md)
