# Module 01 — Getting Started with HTML

## Learning Objectives

By the end of this module, you will be able to:

- Explain what HTML is and how browsers use it
- Set up a simple development environment
- Create and open your first HTML page in a browser
- Understand the basic anatomy of an HTML element

---

## What Is HTML?

**HTML** (HyperText Markup Language) is the standard language for creating web pages. It describes the **structure and content** of a page — headings, paragraphs, links, images, forms, and more.

HTML is **not** a programming language. It is a **markup language**: you wrap content in tags that tell the browser what each piece means.

```
Browser receives HTML → Parses tags → Renders visible page
```

---

## Tools You Need

| Tool | Purpose |
|------|---------|
| **Text editor** | Write HTML files (VS Code recommended) |
| **Web browser** | View and test your pages |
| **File system** | Save files with the `.html` extension |

### VS Code Tips (Optional)

- Install the **Live Server** extension to auto-refresh on save
- Enable **Format Document** for readable indentation
- Use **Emmet** abbreviations (e.g. type `!` + Tab for a basic HTML skeleton)

---

## Your First HTML Page

Every HTML document follows this pattern:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>My First Page</title>
  </head>
  <body>
    <h1>Hello, World!</h1>
    <p>This is my first web page.</p>
  </body>
</html>
```

### Step-by-Step Breakdown

1. `<!DOCTYPE html>` — Tells the browser this is modern HTML5.
2. `<html lang="en">` — Root element; `lang` helps screen readers and search engines.
3. `<head>` — Metadata (not visible on the page).
4. `<body>` — Everything the user sees.

---

## Anatomy of an HTML Element

```html
<p class="intro">Hello</p>
│  │            │     │
│  │            │     └── Closing tag
│  │            └── Content
│  └── Attribute (name="value")
└── Opening tag
```

| Term | Meaning |
|------|---------|
| **Tag** | Keyword in angle brackets, e.g. `<p>` |
| **Element** | Opening tag + content + closing tag |
| **Attribute** | Extra information on an opening tag |
| **Void element** | Self-closing, no content (e.g. `<img>`, `<br>`) |

---

## Examples in This Module

| File | Description |
|------|-------------|
| `examples/01-getting-started/01-hello-world.html` | Minimal first page |
| `examples/01-getting-started/02-element-anatomy.html` | Common elements demonstrated |
| `examples/01-getting-started/03-comments-and-whitespace.html` | Comments and formatting |

Open each file in your browser and use **View Source** (or DevTools) to inspect the markup.

---

## Comments in HTML

Comments are ignored by the browser. Use them for notes to yourself or other developers:

```html
<!-- This is a comment. It won't appear on the page. -->
```

---

## Key Takeaways

- HTML defines **structure**, not visual design (that comes later with CSS).
- Always save files with the `.html` extension.
- Use a proper document structure from the start — it prevents problems later.
- Browsers are forgiving, but **valid, well-formed HTML** is the professional standard.

---

## Exercises

See [exercises/01-getting-started.md](../../exercises/01-getting-started.md).

---

## Next Module

Continue to **[Module 02 — Document Structure](../02-document-structure/README.md)** to learn the `<head>`, meta tags, and page metadata in depth.
