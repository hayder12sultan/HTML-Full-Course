# Module 10 — Accessibility & Best Practices

## Learning Objectives

By the end of this module, you will be able to:

- Apply core web accessibility (a11y) principles in HTML
- Use ARIA attributes when native HTML isn't enough
- Validate HTML and fix common errors
- Follow professional coding conventions

---

## Why Accessibility Matters

The web should work for **everyone**, including people who:

- Use screen readers or keyboard-only navigation
- Have low vision or color blindness
- Rely on captions for video content

Accessible HTML is better HTML — it also improves SEO and usability for all users.

---

## The POUR Principles

| Principle | Meaning |
|-----------|---------|
| **Perceivable** | Content can be seen or heard |
| **Operable** | Interface works with keyboard and assistive tech |
| **Understandable** | Content and UI are clear |
| **Robust** | Works across browsers and assistive technologies |

---

## Essential Accessibility Practices

### 1. Document Language

```html
<html lang="en">
```

### 2. Page Title

Every page needs a unique, descriptive `<title>`.

### 3. Heading Hierarchy

One `<h1>`, no skipped levels — screen readers use headings to navigate.

### 4. Alt Text on Images

Meaningful `alt` for informative images; `alt=""` for decorative ones.

### 5. Form Labels

Every input has an associated `<label>`.

### 6. Link Text

Describe the destination — not "click here."

### 7. Skip Link

```html
<body>
  <a href="#main-content" class="skip-link">Skip to main content</a>
  ...
  <main id="main-content">...</main>
</body>
```

---

## ARIA — Accessible Rich Internet Applications

Use ARIA **only when native HTML can't express the role**:

```html
<!-- Good: native button -->
<button>Close</button>

<!-- Bad: div pretending to be a button -->
<div role="button" tabindex="0">Close</div>
```

### Common ARIA Attributes

| Attribute | Purpose |
|-----------|---------|
| `role` | Defines element type (use native elements first) |
| `aria-label` | Accessible name when visible text isn't enough |
| `aria-labelledby` | References another element's text as label |
| `aria-describedby` | Links to descriptive help text |
| `aria-hidden="true"` | Hides decorative elements from screen readers |
| `aria-live` | Announces dynamic content changes |
| `aria-expanded` | Toggle state (menus, accordions) |
| `aria-current="page"` | Marks current nav item |

```html
<button aria-expanded="false" aria-controls="menu-panel">
  Menu
</button>
<ul id="menu-panel" hidden>...</ul>
```

---

## Keyboard Navigation

- All interactive elements must be reachable with **Tab**
- Use native `<button>`, `<a>`, `<input>` — they handle keyboard by default
- Avoid `tabindex` values greater than `0`
- Visible **focus indicators** are a CSS concern but start with proper HTML

---

## Color and Contrast

Don't rely on color alone to convey information:

```html
<!-- Bad: only color indicates error -->
<input style="border: 2px solid red">

<!-- Good: color + text -->
<p role="alert">Error: Email address is invalid.</p>
```

---

## Validating Your HTML

Use the [W3C Markup Validation Service](https://validator.w3.org/) to check for errors.

Common validation issues:

| Issue | Fix |
|-------|-----|
| Unclosed tags | Match every opening tag with closing/void syntax |
| Duplicate `id` | Make each `id` unique |
| Missing `alt` on `<img>` | Add alt text |
| `<div>` inside `<p>` | Block elements can't go inside `<p>` |
| Missing `<!DOCTYPE html>` | Add as first line |

---

## Professional Coding Conventions

### Indentation

Use 2 spaces consistently (team preference may vary).

### File Naming

```
about.html          ✓ lowercase, hyphens
AboutUs.html        ✗ inconsistent casing
about us.html       ✗ spaces in filenames
```

### Comments

```html
<!-- Main navigation -->
<nav>...</nav>
```

Comment **why**, not **what** the code obviously does.

### Separation of Concerns

| Layer | Responsibility |
|-------|----------------|
| HTML | Structure and content |
| CSS | Presentation |
| JavaScript | Behavior |

Avoid inline `style` and `onclick` in professional projects.

---

## Performance Tips (HTML Level)

- Use `loading="lazy"` on below-the-fold images
- Put scripts at end of `<body>` or use `defer`
- Minimize unnecessary DOM depth
- Prefer semantic elements over div soup

---

## Examples in This Module

| File | Description |
|------|-------------|
| `examples/10-accessibility-and-best-practices/01-accessible-page.html` | Full accessible page template |
| `examples/10-accessibility-and-best-practices/02-aria-patterns.html` | Common ARIA usage |
| `examples/10-accessibility-and-best-practices/03-skip-link.html` | Skip navigation demo |

---

## Key Takeaways

- Accessibility is built into HTML choices — not added at the end.
- Native HTML beats ARIA: `<button>` over `<div role="button">`.
- Validate early and often; fix warnings before they compound.

---

## Exercises

See [exercises/10-accessibility-and-best-practices.md](../../exercises/10-accessibility-and-best-practices.md).

---

## Next Module

Continue to **[Module 11 — Final Project](../11-final-project/README.md)** and build your complete website.
