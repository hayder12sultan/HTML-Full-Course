# Module 03 — Text & Formatting

## Learning Objectives

By the end of this module, you will be able to:

- Use heading levels (`h1`–`h6`) correctly for document outline
- Structure paragraphs and line breaks
- Apply semantic text emphasis (not just visual bold/italic)
- Display code, quotes, and special characters safely

---

## Headings — Document Outline

HTML provides six heading levels:

```html
<h1>Main Page Title</h1>
<h2>Major Section</h2>
<h3>Subsection</h3>
<h4>Sub-subsection</h4>
<h5>Minor heading</h5>
<h6>Smallest heading</h6>
```

### Rules for Headings

1. **One `<h1>` per page** (the main topic).
2. **Don't skip levels** — go from `h2` to `h3`, not `h2` to `h4`.
3. Headings create an **outline** — like a table of contents for screen readers and SEO.

---

## Paragraphs and Line Breaks

```html
<p>This is a paragraph. Browsers add space before and after it.</p>
<p>This is another paragraph.</p>
```

### Line Break vs. New Paragraph

```html
<!-- New paragraph (preferred for blocks of text) -->
<p>Line one.</p>
<p>Line two.</p>

<!-- Line break within same paragraph (addresses, poems, lyrics) -->
<p>123 Main Street<br>Springfield, IL 62701</p>
```

Use `<br>` sparingly. For layout spacing, use CSS later — not multiple `<br>` tags.

---

## Semantic Text Formatting

Prefer **meaning** over appearance:

| Element | Meaning | Example |
|---------|---------|---------|
| `<strong>` | Strong importance | Warnings, key terms |
| `<em>` | Emphasis (stress) | *She* did it, not *he* |
| `<mark>` | Highlighted text | Search result highlights |
| `<small>` | Side comments, fine print | Copyright notices |
| `<sub>` / `<sup>` | Subscript / superscript | H₂O, E=mc² |
| `<del>` | Deleted text | ~~Old price~~ |
| `<ins>` | Inserted text | New content in revisions |

### Avoid Deprecated Tags

| Don't use | Use instead |
|-----------|-------------|
| `<b>` for importance | `<strong>` |
| `<i>` for emphasis | `<em>` |
| `<u>` for underline | CSS `text-decoration` |

`<b>` and `<i>` still exist for stylistic bold/italic without semantic meaning, but prefer `<strong>` and `<em>` in most cases.

---

## Quotes and Citations

```html
<blockquote cite="https://example.com/source">
  <p>It always seems impossible until it's done.</p>
  <footer>— Nelson Mandela</footer>
</blockquote>

<p>As Einstein said, <q cite="https://example.com">Imagination is more important than knowledge.</q></p>
```

| Element | Use case |
|---------|----------|
| `<blockquote>` | Long, block-level quotation |
| `<q>` | Short, inline quotation |
| `<cite>` | Title of a work (book, film, article) |

---

## Code and Preformatted Text

```html
<p>Use the <code>console.log()</code> method to debug.</p>

<pre><code>
function greet(name) {
  return "Hello, " + name;
}
</code></pre>
```

- `<code>` — inline code snippet
- `<pre>` — preserves whitespace (used with `<code>` for blocks)

---

## Special Characters (Entities)

Some characters must be escaped in HTML:

| Character | Entity | Name |
|-----------|--------|------|
| `<` | `&lt;` | Less than |
| `>` | `&gt;` | Greater than |
| `&` | `&amp;` | Ampersand |
| `"` | `&quot;` | Double quote |
| `©` | `&copy;` | Copyright |

```html
<p>To display &lt;div&gt;, write &amp;lt;div&amp;gt;</p>
```

Modern UTF-8 pages can often use literal characters (©, →), but entities are still useful in attributes and tutorials.

---

## Horizontal Rule

```html
<hr>
```

Creates a thematic break between sections. Style it with CSS, not multiple `<hr>` tags for spacing.

---

## Examples in This Module

| File | Description |
|------|-------------|
| `examples/03-text-and-formatting/01-headings.html` | Heading hierarchy demo |
| `examples/03-text-and-formatting/02-semantic-text.html` | strong, em, mark, etc. |
| `examples/03-text-and-formatting/03-quotes-and-code.html` | blockquote, code blocks |
| `examples/03-text-and-formatting/04-article-sample.html` | Realistic article layout |

---

## Key Takeaways

- Headings define structure — never choose them based on font size alone.
- Use semantic tags so meaning survives when CSS is removed.
- Escape special characters when showing HTML code as text.

---

## Exercises

See [exercises/03-text-and-formatting.md](../../exercises/03-text-and-formatting.md).

---

## Next Module

Continue to **[Module 04 — Links & Navigation](../04-links-and-navigation/README.md)**.
