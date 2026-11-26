# React Hook Form + Zod: Complete Tutorial Notes

> Notes based on the tutorial by Cosden Solutions. All code is reconstructed from the walkthrough in the transcript (TypeScript, Tailwind classes for styling).

---

## Table of Contents

1. [Why use a form library?](#1-why-use-a-form-library)
2. [The native React approach (the problem)](#2-the-native-react-approach-the-problem)
3. [Rebuilding with React Hook Form](#3-rebuilding-with-react-hook-form)
4. [Built-in validation with `register`](#4-built-in-validation-with-register)
5. [Custom error messages](#5-custom-error-messages)
6. [Displaying errors in the UI](#6-displaying-errors-in-the-ui)
7. [Async submit and `isSubmitting`](#7-async-submit-and-issubmitting)
8. [Server errors with `setError`](#8-server-errors-with-seterror)
9. [Default values](#9-default-values)
10. [Zod: the recommended approach](#10-zod-the-recommended-approach)
11. [Final complete code](#11-final-complete-code)
12. [Quick reference cheat sheet](#12-quick-reference-cheat-sheet)

---

## 1. Why use a form library?

- React handles most things very well, but **forms are not one of them** when done natively.
- Natively, you often spend more time *preventing* default browser behavior than using it.
- **React Hook Form** makes it easy to build **complex and performant** forms.
- **Important caveat from the author:** for a very simple form (e.g. email + password), a library is arguably overkill and the native approach is fine. The problem is that the native approach **doesn't scale**.

---

## 2. The native React approach (the problem)

A simple login form with an email and password, written without any library.

### JSX

```tsx
<form onSubmit={handleSubmit}>
  <input
    type="text"
    value={email}
    onChange={(e) => setEmail(e.target.value)}
  />
  {errors.email && <div className="text-red-500">{errors.email}</div>}

  <input
    type="password"
    value={password}
    onChange={(e) => setPassword(e.target.value)}
  />
  {errors.password && <div className="text-red-500">{errors.password}</div>}

  <button type="submit">Submit</button>
</form>
```

### Logic

```tsx
import { useState } from "react";

const [email, setEmail] = useState("");
const [password, setPassword] = useState("");
const [errors, setErrors] = useState<{ email?: string; password?: string } | null>(null);

const handleSubmit = (e: React.FormEvent) => {
  e.preventDefault();      // stop default browser submission
  setErrors(null);         // new submission -> reset errors

  // very basic manual validation
  if (!email.includes("@")) {
    setErrors({ email: "Email must include @" });
    return;
  }

  // validated
  console.log("Form submitted");
};
```

### Why this doesn't scale

| Pain point | Detail |
|---|---|
| New field = lots of boilerplate | New state, new `value`, new `onChange`, new input |
| Errors object | Must add each new field to it, and to the reset logic |
| Manual validation | You write all of it yourself |
| Async submit | Need your own `loading` state, set `true` before and `false` after the request |
| Prevent double submit | Must manually disable the button using that loading state |

With 10 inputs this becomes a huge amount of code.

---

## 3. Rebuilding with React Hook Form

### Step 0: Install

```bash
npm install react-hook-form
```

### Step 1: Strip the old code

Remove: the `useState` calls, `handleSubmit`, `value`/`onChange` on inputs, and the error rendering. Leave a plain form with two inputs.

### Step 2: Add `useForm`

```tsx
import { useForm } from "react-hook-form";

const form = useForm();
```

### Step 3: Type the fields (TypeScript only)

```tsx
type FormFields = {
  email: string;
  password: string;
};

const { register } = useForm<FormFields>();
```

With this, everything in React Hook Form is properly typed and `register("...")` gives autocomplete (`"email"` or `"password"`).

### Step 4: Register the inputs

`register` connects an input to the form. Spread its return value onto the input.

```tsx
<input {...register("email")} type="text" placeholder="Email" />
<input {...register("password")} type="password" placeholder="Password" />
```

From now on, whenever the user types, the value is sent to React Hook Form, which manages it for you. No `value` or `onChange` needed.

### Step 5: Create the submit handler

```tsx
import { useForm, SubmitHandler } from "react-hook-form";

const onSubmit: SubmitHandler<FormFields> = (data) => {
  console.log(data);
};
```

- `SubmitHandler<FormFields>` types `data` (skip this in plain JavaScript).
- **`data` is NOT the form event.** It is an object of the field values: `{ email: "...", password: "..." }`.

### Step 6: Wire it up with `handleSubmit`

Don't pass `onSubmit` directly to the form. Wrap it in `handleSubmit` from `useForm`.

```tsx
const { register, handleSubmit } = useForm<FormFields>();

<form onSubmit={handleSubmit(onSubmit)}>
  ...
</form>
```

**What `handleSubmit` does:**
1. Prevents the default form behavior.
2. Validates the fields.
3. Only if valid, calls your `onSubmit` with the typed form data.

### Result so far

```tsx
import { useForm, SubmitHandler } from "react-hook-form";

type FormFields = {
  email: string;
  password: string;
};

const App = () => {
  const { register, handleSubmit } = useForm<FormFields>();

  const onSubmit: SubmitHandler<FormFields> = (data) => {
    console.log(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register("email")} type="text" placeholder="Email" />
      <input {...register("password")} type="password" placeholder="Password" />
      <button type="submit">Submit</button>
    </form>
  );
};
```

Pressing submit now logs `{ email: "", password: "" }`. The form works, but there is still no validation.

---

## 4. Built-in validation with `register`

`register` accepts an **optional second argument**: an options object that defines validation for that field.

### `required`

```tsx
<input {...register("email", { required: true })} type="text" placeholder="Email" />
<input {...register("password", { required: true })} type="password" placeholder="Password" />
```

The form will not submit until each field has a value.

### `pattern` (regex)

```tsx
<input
  {...register("email", {
    required: true,
    pattern: /^[^\s@]+@[^\s@]+\.[^\s@]+$/,
  })}
/>
```

### `minLength`

```tsx
<input
  {...register("password", {
    required: true,
    minLength: 8,
  })}
/>
```

### `validate` (custom validation function)

Receives the field's `value`. Return `true` if valid.

```tsx
<input
  {...register("email", {
    required: true,
    validate: (value) => value.includes("@"),
  })}
/>
```

### Other options

There are more, such as `maxLength`, `min`, `max`. See the React Hook Form docs for the full list.

---

## 5. Custom error messages

Currently the form blocks submission but shows the user nothing. To provide messages, **replace booleans with strings or objects**.

### `required`: use a string

```tsx
{...register("email", { required: "Email is required" })}
{...register("password", { required: "Password is required" })}
```

### `validate`: return a string when invalid

> In the valid case you **must still return `true`**. Only on failure do you return a string, which becomes the error message.

```tsx
{...register("email", {
  required: "Email is required",
  validate: (value) => {
    if (!value.includes("@")) {
      return "Email must include @";
    }
    return true;
  },
})}
```

### `minLength`: use an object with `value` and `message`

```tsx
{...register("password", {
  required: "Password is required",
  minLength: {
    value: 8,
    message: "Password must have at least 8 characters",
  },
})}
```

---

## 6. Displaying errors in the UI

Get `errors` from `formState`.

```tsx
const {
  register,
  handleSubmit,
  formState: { errors },
} = useForm<FormFields>();
```

- `errors` is typed as `FieldErrors<FormFields>`.
- It's an object with a key for each field that has an error.
- Each error has an optional `message` (`string | undefined`).

### Render below each input

```tsx
<input {...register("email", { /* ... */ })} type="text" placeholder="Email" />
{errors.email && (
  <div className="text-red-500">{errors.email.message}</div>
)}

<input {...register("password", { /* ... */ })} type="password" placeholder="Password" />
{errors.password && (
  <div className="text-red-500">{errors.password.message}</div>
)}
```

### Gotcha from the video

At first the error `div` rendered (so the error existed), but it was **empty**. The reason: `message` is `undefined` unless you define a message in your validation rule (see section 5).

### Behavior

- Press submit with empty fields: "Email is required".
- Type one letter: message updates automatically to "Email must include @".
- Add `@`: the error disappears.
- Password: type one character, you get the "at least 8 characters" error until you reach 8.

---

## 7. Async submit and `isSubmitting`

Make `onSubmit` an `async` function and `await` something (e.g. a server request). The video simulates this with a 1-second delay.

```tsx
const onSubmit: SubmitHandler<FormFields> = async (data) => {
  await new Promise((resolve) => setTimeout(resolve, 1000));
  console.log(data);
};
```

### `isSubmitting`

`formState` also exposes `isSubmitting`, a boolean that is `true` while your async `onSubmit` is running.

```tsx
const {
  register,
  handleSubmit,
  formState: { errors, isSubmitting },
} = useForm<FormFields>();

<button disabled={isSubmitting} type="submit">
  {isSubmitting ? "Loading..." : "Submit"}
</button>
```

**Key takeaway:** no custom loading state, no manual `true`/`false` toggling. Just make the function async. React Hook Form handles the rest. The button is disabled during submission, which also prevents duplicate submits.

---

## 8. Server errors with `setError`

Backends can fail (e.g. invalid credentials, email already taken). You can plug those errors straight into the form with `setError`.

```tsx
const {
  register,
  handleSubmit,
  setError,
  formState: { errors, isSubmitting },
} = useForm<FormFields>();

const onSubmit: SubmitHandler<FormFields> = async (data) => {
  try {
    await new Promise((resolve) => setTimeout(resolve, 1000));
    throw new Error(); // simulate a backend failure
    console.log(data);
  } catch (error) {
    setError("email", {
      message: "This email is already taken",
    });
  }
};
```

The message now appears under the email input, as if it were a validation error.

### Form-level errors with `root`

If an error doesn't belong to a specific input, use `"root"` instead of a field name. Options are `"email"`, `"password"`, or `"root"`.

```tsx
setError("root", {
  message: "This email is already taken",
});
```

Render it anywhere, e.g. below the button:

```tsx
<button disabled={isSubmitting} type="submit">
  {isSubmitting ? "Loading..." : "Submit"}
</button>
{errors.root && (
  <div className="text-red-500">{errors.root.message}</div>
)}
```

---

## 9. Default values

Useful for **edit forms**, where you pre-populate an existing entity. Pass `defaultValues` to `useForm`.

```tsx
const { register, handleSubmit } = useForm<FormFields>({
  defaultValues: {
    email: "test@email.com",
  },
});
```

- You don't have to provide every field. Only the ones you want pre-filled.
- The email input is now pre-populated on load.

---

## 10. Zod: the recommended approach

Define validation **once, in a schema**, and let Zod handle validation and TypeScript types.

### Install

```bash
npm install @hookform/resolvers zod
```

- `@hookform/resolvers` provides resolvers to plug validation libraries into the form.
- `zod` is a popular validation library (it does more than validation, but that's the focus here).

### Step 1: Define the schema

```tsx
import { z } from "zod";

const schema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
});
```

- `z.string().email()` checks it's a string **and** a valid email (far more thorough than the `includes("@")` check).
- `z.string().min(8)` checks at least 8 characters (same as our `minLength`).

### Step 2: Infer the type (delete your manual type)

```tsx
type FormFields = z.infer<typeof schema>;
```

This produces `{ email: string; password: string }` automatically, so you no longer maintain types by hand.

### Step 3: Connect with `zodResolver`

```tsx
import { zodResolver } from "@hookform/resolvers/zod";

const { register, handleSubmit } = useForm<FormFields>({
  defaultValues: {
    email: "test@email.com",
  },
  resolver: zodResolver(schema),
});
```

### Step 4: Simplify the inputs

Remove all the validation options from `register`.

```tsx
<input {...register("email")} type="text" placeholder="Email" />
<input {...register("password")} type="password" placeholder="Password" />
```

### Resulting behavior

- Error messages now come from Zod (e.g. "Invalid email", "String must contain at least 8 character(s)").
- Email stays invalid until it is a proper address like `a@email.com`.
- Password error stays until 8 characters are entered.

### Custom Zod messages (optional extra, not shown in the video)

You can pass a message as an argument if you don't want the defaults:

```tsx
const schema = z.object({
  email: z.string().email("Invalid email address"),
  password: z.string().min(8, "Password must have at least 8 characters"),
});
```

### Benefits summarized

| Benefit | Explanation |
|---|---|
| Less code | Validation lives in one schema, not scattered across `register` calls |
| Stronger validation | `.email()` does more than a manual `@` check |
| No manual types | `z.infer<typeof schema>` generates them |
| State management included | RHF handles values, errors, and submit state |

---

## 11. Final complete code

Combines everything: Zod validation, default values, async submit, `isSubmitting`, field error display, and a root error from `setError`.

```tsx
import { useForm, SubmitHandler } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";

const schema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
});

type FormFields = z.infer<typeof schema>;

const App = () => {
  const {
    register,
    handleSubmit,
    setError,
    formState: { errors, isSubmitting },
  } = useForm<FormFields>({
    defaultValues: {
      email: "test@email.com",
    },
    resolver: zodResolver(schema),
  });

  const onSubmit: SubmitHandler<FormFields> = async (data) => {
    try {
      // simulate a backend call
      await new Promise((resolve) => setTimeout(resolve, 1000));
      throw new Error();
      console.log(data);
    } catch (error) {
      setError("root", {
        message: "This email is already taken",
      });
    }
  };

  return (
    <form className="flex flex-col gap-2" onSubmit={handleSubmit(onSubmit)}>
      <input {...register("email")} type="text" placeholder="Email" />
      {errors.email && (
        <div className="text-red-500">{errors.email.message}</div>
      )}

      <input {...register("password")} type="password" placeholder="Password" />
      {errors.password && (
        <div className="text-red-500">{errors.password.message}</div>
      )}

      <button disabled={isSubmitting} type="submit">
        {isSubmitting ? "Loading..." : "Submit"}
      </button>
      {errors.root && (
        <div className="text-red-500">{errors.root.message}</div>
      )}
    </form>
  );
};

export default App;
```

---

## 12. Quick reference cheat sheet

### What `useForm` gives you

| Item | Purpose |
|---|---|
| `register("field", options?)` | Connects an input to the form; optional validation rules |
| `handleSubmit(fn)` | Prevents default, validates, then calls `fn(data)` |
| `formState.errors` | Object of field errors (`errors.field?.message`) |
| `formState.isSubmitting` | `true` while an async `onSubmit` is running |
| `setError("field" \| "root", { message })` | Manually set an error (e.g. from the backend) |

### `useForm` options

| Option | Purpose |
|---|---|
| `defaultValues` | Pre-populate fields (partial is fine) |
| `resolver` | Plug in an external validator, e.g. `zodResolver(schema)` |

### Built-in `register` validation options

| Option | Plain form | With message |
|---|---|---|
| `required` | `true` | `"Field is required"` |
| `pattern` | `/regex/` | `{ value: /regex/, message: "..." }` |
| `minLength` | `8` | `{ value: 8, message: "..." }` |
| `validate` | `(v) => boolean` | `(v) => true \| "error message"` |

### Key points to remember

- **`handleSubmit` gives you form data, not the event.**
- **Return `true` from `validate` when valid**; return a string only for the error message.
- **`message` is `undefined` unless you define one** (or use Zod, which provides defaults).
- **No manual loading state:** make `onSubmit` async and use `isSubmitting`.
- **Use `"root"` in `setError`** for errors that belong to the whole form.
- **Use Zod + `zodResolver`** to centralize validation and infer types.
- **For tiny forms**, native React state is still fine. Reach for React Hook Form when forms grow.
