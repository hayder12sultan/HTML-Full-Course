# Module 09 — Attributes & Metadata

## Learning Objectives

By the end of this module, you will be able to:

- Use global HTML attributes effectively
- Apply `id`, `class`, and `data-*` attributes correctly
- Configure SEO-friendly meta tags
- Add Open Graph and Twitter Card metadata for social sharing

---

## Global Attributes

These work on **almost every** HTML element:

| Attribute | Purpose | Example |
|-----------|---------|---------|
| `id` | Unique identifier | `id="contact"` |
| `class` | Reusable identifier(s) | `class="btn btn-primary"` |
| `style` | Inline CSS (avoid when possible) | `style="color: red;"` |
| `title` | Advisory tooltip | `title="More info"` |
| `hidden` | Hide element | `hidden` |
| `tabindex` | Tab order | `tabindex="0"` |
| `lang` | Language override | `<span lang="fr">bonjour</span>` |
| `data-*` | Custom data | `data-user-id="42"` |

---

## id vs. class

```html
<nav id="main-nav" class="nav horizontal">
  <a class="nav-link active" href="/">Home</a>
  <a class="nav-link" href="/about">About</a>
</nav>
```

| | `id` | `class` |
|---|------|---------|
| **Uniqueness** | One per page | Reusable many times |
| **Used for** | Anchors, ARIA references, JS hooks | Styling, grouping |
| **CSS selector** | `#main-nav` | `.nav-link` |

---

## Data Attributes

Store custom data for JavaScript without non-standard attributes:

```html
<button data-product-id="SKU-1234" data-price="29.99">
  Add to cart
</button>
```

Access in JavaScript: `element.dataset.productId`

---

## SEO Meta Tags

```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>HTML Course — Learn Web Development</title>
  <meta name="description" content="A free step-by-step HTML course with examples and exercises.">
  <meta name="author" content="Your Name">
  <meta name="robots" content="index, follow">

  <link rel="canonical" href="https://yoursite.com/html-course/">
</head>
```

| Tag | Purpose |
|-----|---------|
| `<title>` | Most important on-page SEO factor |
| `description` | Shown in search result snippets (~155 chars) |
| `robots` | Tell crawlers to index or not |
| `canonical` | Preferred URL when duplicates exist |

---

## Open Graph (Social Sharing)

When someone shares your page on Facebook, LinkedIn, etc.:

```html
<meta property="og:title" content="HTML Course — Learn Web Development">
<meta property="og:description" content="Master HTML from scratch with hands-on examples.">
<meta property="og:image" content="https://yoursite.com/images/og-preview.jpg">
<meta property="og:url" content="https://yoursite.com/html-course/">
<meta property="og:type" content="website">
```

---

## Twitter Cards

```html
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="HTML Course">
<meta name="twitter:description" content="Master HTML from scratch.">
<meta name="twitter:image" content="https://yoursite.com/images/twitter-card.jpg">
```

---

## Favicon Variants

```html
<link rel="icon" href="/favicon.ico" sizes="any">
<link rel="icon" href="/icon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
```

---

## Custom Meta Example

```html
<meta name="theme-color" content="#2563eb">
<meta name="color-scheme" content="light dark">
```

---

## Examples in This Module

| File | Description |
|------|-------------|
| `examples/09-attributes-and-metadata/01-global-attributes.html` | id, class, data-* demo |
| `examples/09-attributes-and-metadata/02-seo-head.html` | Complete SEO head section |
| `examples/09-attributes-and-metadata/03-social-meta.html` | Open Graph + Twitter |

---

## Key Takeaways

- Use `id` for unique targets; `class` for reusable styling hooks.
- Every public page needs a unique, descriptive `<title>` and `description`.
- Social meta tags control how links appear when shared.

---

## Exercises

See [exercises/09-attributes-and-metadata.md](../../exercises/09-attributes-and-metadata.md).

---

## Next Module

Continue to **[Module 10 — Accessibility & Best Practices](../10-accessibility-and-best-practices/README.md)**.
