# Module 02 — Document Structure

## Learning Objectives

By the end of this module, you will be able to:

- Build a complete, valid HTML5 document skeleton
- Configure essential `<head>` metadata
- Use character encoding and viewport settings correctly
- Link external resources (stylesheets, favicons)

---

## The HTML5 Document Skeleton

Every professional HTML page starts with this structure:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="A short summary of this page.">
  <title>Page Title — Site Name</title>
  <link rel="stylesheet" href="styles.css">
  <link rel="icon" href="favicon.ico" type="image/x-icon">
</head>
<body>
  <!-- Visible content goes here -->
</body>
</html>
```

---

## The `<head>` Section

The `<head>` contains **metadata** — information *about* the page, not displayed as main content.

### Essential Meta Tags

| Tag | Purpose |
|-----|---------|
| `<meta charset="UTF-8">` | Supports all characters (letters, emoji, accents) |
| `<meta name="viewport" ...>` | Makes pages work on mobile devices |
| `<meta name="description" ...>` | Summary for search engine results |
| `<title>` | Text shown in the browser tab and search results |

### Viewport Meta Tag

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

Without this, mobile browsers zoom out and show a tiny desktop-sized page. Always include it.

---

## Linking External Resources

### Stylesheet

```html
<link rel="stylesheet" href="css/styles.css">
```

### Favicon (Tab Icon)

```html
<link rel="icon" href="assets/favicon.ico" type="image/x-icon">
```

### Preconnect (Performance — Advanced)

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
```

---

## The `<body>` Section

All visible content lives in `<body>`. We will organize it with semantic elements in Module 08; for now, think of it as the canvas for your page.

---

## Document Language

Always set `lang` on the `<html>` element:

```html
<html lang="en">
```

For French: `lang="fr"`. For Arabic: `lang="ar"`. This helps assistive technology and search engines.

---

## Examples in This Module

| File | Description |
|------|-------------|
| `examples/02-document-structure/01-full-skeleton.html` | Complete document template |
| `examples/02-document-structure/02-head-metadata.html` | Meta tags explained inline |
| `examples/02-document-structure/03-linked-resources.html` | External CSS and favicon |

---

## Common Mistakes to Avoid

| Mistake | Fix |
|---------|-----|
| Missing `<!DOCTYPE html>` | Always include it as the first line |
| Placing visible content in `<head>` | Only metadata in `<head>` |
| Forgetting `charset` | Add `<meta charset="UTF-8">` |
| Duplicate `<title>` tags | One `<title>` per page |

---

## Key Takeaways

- The document skeleton is reusable — copy it for every new page.
- The `<head>` affects SEO, accessibility, and mobile behavior.
- Consistent structure makes team projects and maintenance easier.

---

## Exercises

See [exercises/02-document-structure.md](../../exercises/02-document-structure.md).

---

## Next Module

Continue to **[Module 03 — Text & Formatting](../03-text-and-formatting/README.md)**.
