# Module 07 — Forms & User Input

## Learning Objectives

By the end of this module, you will be able to:

- Build HTML forms with proper structure
- Use common input types and attributes
- Associate labels with inputs for accessibility
- Apply HTML5 validation attributes
- Group related fields with fieldset and legend

---

## Basic Form Structure

```html
<form action="/submit" method="post">
  <!-- form controls go here -->
  <button type="submit">Send</button>
</form>
```

| Attribute | Purpose |
|-----------|---------|
| `action` | URL that processes the form |
| `method` | `get` (URL params) or `post` (request body) |
| `novalidate` | Disable browser validation (use carefully) |

For learning, you can use `action="#"` and `method="get"` — submission won't go anywhere until you add a backend.

---

## Labels — Always Use Them

```html
<label for="email">Email address</label>
<input type="email" id="email" name="email" required>
```

Every input needs:

1. A `<label>` linked with `for` matching the input's `id`
2. A `name` attribute (used when data is submitted)

### Alternative: Wrapping Label

```html
<label>
  Email address
  <input type="email" name="email" required>
</label>
```

---

## Common Input Types

| Type | Use case | Example |
|------|----------|---------|
| `text` | Single-line text | Name, username |
| `email` | Email address | Validates @ format |
| `password` | Hidden text | Passwords |
| `tel` | Phone number | Mobile keyboards adapt |
| `url` | Web address | https://... |
| `number` | Numeric values | Age, quantity |
| `date` | Date picker | Birth date |
| `checkbox` | Multiple selections | Interests |
| `radio` | Single choice from group | Gender, plan tier |
| `file` | File upload | Resume, photo |
| `hidden` | Hidden data | CSRF tokens |
| `search` | Search field | Site search |

```html
<input type="text" name="username" placeholder="johndoe" maxlength="30">
<input type="number" name="age" min="18" max="120" step="1">
<input type="date" name="start-date" min="2025-01-01">
```

---

## Textarea

For multi-line text:

```html
<label for="message">Message</label>
<textarea id="message" name="message" rows="5" cols="40" maxlength="500"></textarea>
```

---

## Select Dropdown

```html
<label for="country">Country</label>
<select id="country" name="country" required>
  <option value="">— Select —</option>
  <option value="us">United States</option>
  <option value="uk">United Kingdom</option>
  <option value="ca">Canada</option>
</select>
```

### Multi-select and Optgroups

```html
<select name="skills" multiple size="4">
  <optgroup label="Frontend">
    <option value="html">HTML</option>
    <option value="css">CSS</option>
  </optgroup>
  <optgroup label="Backend">
    <option value="node">Node.js</option>
    <option value="python">Python</option>
  </optgroup>
</select>
```

---

## Checkboxes and Radio Buttons

```html
<fieldset>
  <legend>Notification preferences</legend>
  <label>
    <input type="checkbox" name="notify-email" value="yes">
    Email me updates
  </label>
  <label>
    <input type="checkbox" name="notify-sms" value="yes">
    SMS notifications
  </label>
</fieldset>

<fieldset>
  <legend>Choose a plan</legend>
  <label>
    <input type="radio" name="plan" value="free" checked>
    Free
  </label>
  <label>
    <input type="radio" name="plan" value="pro">
    Pro
  </label>
</fieldset>
```

Radio buttons in a group share the same `name` — only one can be selected.

---

## Buttons

```html
<button type="submit">Submit form</button>
<button type="reset">Clear form</button>
<button type="button">Custom action (needs JavaScript)</button>
```

Prefer `<button>` over `<input type="submit">` — buttons are more flexible.

---

## HTML5 Validation Attributes

| Attribute | Effect |
|-----------|--------|
| `required` | Field must have a value |
| `minlength` / `maxlength` | Text length limits |
| `min` / `max` / `step` | Numeric/date constraints |
| `pattern` | Regex pattern match |
| `type="email"` | Basic email format check |

```html
<input type="text" name="zip" pattern="[0-9]{5}" title="5-digit US ZIP code">
```

---

## Fieldset and Legend

Group related controls:

```html
<fieldset>
  <legend>Shipping address</legend>
  <!-- address fields -->
</fieldset>
```

---

## Examples in This Module

| File | Description |
|------|-------------|
| `examples/07-forms-and-input/01-basic-form.html` | Simple contact form |
| `examples/07-forms-and-input/02-input-types.html` | All common input types |
| `examples/07-forms-and-input/03-validation.html` | HTML5 validation demo |
| `examples/07-forms-and-input/04-registration-form.html` | Complete registration form |

---

## Key Takeaways

- Labels are not optional — they are required for accessibility.
- Every input needs a `name` to be submitted with the form.
- Use the most specific `type` for better UX on mobile devices.
- Group related fields with `<fieldset>` and `<legend>`.

---

## Exercises

See [exercises/07-forms-and-input.md](../../exercises/07-forms-and-input.md).

---

## Next Module

Continue to **[Module 08 — Semantic HTML](../08-semantic-html/README.md)**.
