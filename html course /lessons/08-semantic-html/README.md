# Module 08 — Semantic HTML

## Learning Objectives

By the end of this module, you will be able to:

- Explain why semantic HTML matters
- Structure pages with landmark elements
- Use content-specific elements (`article`, `section`, `aside`)
- Build a logical document outline for accessibility and SEO

---

## What Is Semantic HTML?

**Semantic HTML** uses elements that describe the **meaning** of content, not just its appearance.

```html
<!-- Non-semantic (avoid for structure) -->
<div class="header">...</div>
<div class="nav">...</div>

<!-- Semantic (preferred) -->
<header>...</header>
<nav>...</nav>
```

Benefits:

- **Accessibility** — screen readers navigate by landmarks
- **SEO** — search engines understand page structure
- **Maintainability** — code reads like the content it represents

---

## Page Landmarks

```html
<body>
  <header>
    <!-- Site logo, title, maybe top nav -->
  </header>

  <nav aria-label="Main">
    <!-- Primary navigation links -->
  </nav>

  <main>
    <!-- Primary unique content — one per page -->
  </main>

  <aside>
    <!-- Sidebar, related links, ads -->
  </aside>

  <footer>
    <!-- Copyright, contact, secondary links -->
  </footer>
</body>
```

| Element | Purpose |
|---------|---------|
| `<header>` | Introductory content for a page or section |
| `<nav>` | Navigation links |
| `<main>` | Primary content (one per page, not inside `<article>`, `<aside>`, `<header>`, `<footer>`, or `<nav>`) |
| `<aside>` | Tangentially related content |
| `<footer>` | Footer for page or nearest section |

---

## Content Elements

```html
<main>
  <article>
    <header>
      <h1>How to Learn HTML in 30 Days</h1>
      <p>Published <time datetime="2025-06-01">June 1, 2025</time> by Jane Doe</p>
    </header>

    <section>
      <h2>Week 1: Foundations</h2>
      <p>...</p>
    </section>

    <section>
      <h2>Week 2: Structure</h2>
      <p>...</p>
    </section>

    <footer>
      <p>Tags: <a href="#">HTML</a>, <a href="#">Beginner</a></p>
    </footer>
  </article>

  <aside>
    <h2>Related articles</h2>
    <ul>...</ul>
  </aside>
</main>
```

| Element | Purpose |
|---------|---------|
| `<article>` | Self-contained content (blog post, product, comment) |
| `<section>` | Thematic grouping with a heading |
| `<time datetime="...">` | Machine-readable date/time |
| `<address>` | Contact info for author/organization |

---

## When to Use `<section>` vs. `<div>`

Use `<section>` when:

- The block has a **heading**
- It represents a **distinct theme** in the document

Use `<div>` when:

- You need a **generic container** with no semantic meaning (often for CSS/JS hooks)

---

## Nested Structure Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Semantic Page Example</title>
</head>
<body>
  <header>
    <p>The Daily Developer</p>
    <nav aria-label="Main">
      <ul>
        <li><a href="/">Home</a></li>
        <li><a href="/blog">Blog</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <h1>Latest News</h1>
    <article>
      <h2>HTML5 Turns 10</h2>
      <p>Article content...</p>
    </article>
  </main>

  <footer>
    <p>&copy; 2025 The Daily Developer</p>
    <address>
      Contact: <a href="mailto:hello@example.com">hello@example.com</a>
    </address>
  </footer>
</body>
</html>
```

---

## Examples in This Module

| File | Description |
|------|-------------|
| `examples/08-semantic-html/01-landmarks.html` | header, nav, main, footer |
| `examples/08-semantic-html/02-article-layout.html` | article, section, aside |
| `examples/08-semantic-html/03-blog-page.html` | Full blog post structure |
| `examples/08-semantic-html/04-product-page.html` | E-commerce content structure |

---

## Key Takeaways

- One `<main>` per page — skip links often target it.
- `<article>` can contain its own `<header>` and `<footer>`.
- Semantic structure helps everyone: users, developers, and search engines.

---

## Exercises

See [exercises/08-semantic-html.md](../../exercises/08-semantic-html.md).

---

## Next Module

Continue to **[Module 09 — Attributes & Metadata](../09-attributes-and-metadata/README.md)**.
