# Module 04 — Links & Navigation

## Learning Objectives

By the end of this module, you will be able to:

- Create hyperlinks with the `<a>` element
- Link to external sites, local files, email, and phone numbers
- Use anchor links to jump within a page
- Build accessible navigation menus

---

## The Anchor Element

```html
<a href="https://developer.mozilla.org">MDN Web Docs</a>
```

| Attribute | Purpose |
|-----------|-----|
| `href` | Destination URL or path (required) |
| `target` | Where to open the link (`_blank` = new tab) |
| `rel` | Relationship (`noopener noreferrer` with `target="_blank"`) |
| `download` | Hint to download instead of navigate |
| `title` | Extra tooltip info (use sparingly) |

---

## Types of Links

### External Link

```html
<a href="https://www.example.com" target="_blank" rel="noopener noreferrer">
  Visit Example (opens in new tab)
</a>
```

Always use `rel="noopener noreferrer"` with `target="_blank"` for security.

### Internal Link (Same Site)

```html
<a href="about.html">About Us</a>
<a href="../index.html">Back to Home</a>
```

Paths are relative to the **current file's location**.

### Anchor Link (Same Page)

```html
<a href="#contact">Jump to Contact</a>

<!-- Later on the page -->
<section id="contact">
  <h2>Contact</h2>
</section>
```

### Email and Phone

```html
<a href="mailto:hello@example.com">Email us</a>
<a href="tel:+15551234567">Call (555) 123-4567</a>
```

---

## Link Text Best Practices

| Bad | Good |
|-----|------|
| [Click here](#) | [Read our privacy policy](#) |
| [More](#) | [View full course outline](#) |
| [Link](#) | [MDN HTML reference](https://developer.mozilla.org) |

Link text should **describe the destination**. Screen reader users often navigate by links alone.

---

## Navigation with Lists

Professional sites wrap nav links in a list inside a `<nav>` element:

```html
<nav aria-label="Main navigation">
  <ul>
    <li><a href="index.html" aria-current="page">Home</a></li>
    <li><a href="about.html">About</a></li>
    <li><a href="contact.html">Contact</a></li>
  </ul>
</nav>
```

- `aria-label` — names the nav region for assistive tech
- `aria-current="page"` — marks the active link

---

## Download Links

```html
<a href="assets/resume.pdf" download="Jane-Doe-Resume.pdf">
  Download Resume (PDF)
</a>
```

---

## Examples in This Module

| File | Description |
|------|-------------|
| `examples/04-links-and-navigation/01-basic-links.html` | External, internal, anchor links |
| `examples/04-links-and-navigation/02-navigation-menu.html` | Multi-page nav structure |
| `examples/04-links-and-navigation/03-contact-links.html` | mailto, tel, download |

---

## Key Takeaways

- Links are the foundation of the web — use them thoughtfully.
- Descriptive link text improves accessibility and SEO.
- Organize site navigation consistently across all pages.

---

## Exercises

See [exercises/04-links-and-navigation.md](../../exercises/04-links-and-navigation.md).

---

## Next Module

Continue to **[Module 05 — Images & Media](../05-images-and-media/README.md)**.
