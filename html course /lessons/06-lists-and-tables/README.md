# Module 06 — Lists & Tables

## Learning Objectives

By the end of this module, you will be able to:

- Create ordered, unordered, and definition lists
- Nest lists correctly
- Build accessible data tables
- Use table headers, scope, and captions

---

## Unordered Lists

For items where order doesn't matter:

```html
<ul>
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
</ul>
```

Browsers display bullets by default; style with CSS later.

---

## Ordered Lists

For sequential or ranked items:

```html
<ol>
  <li>Preheat the oven to 350°F</li>
  <li>Mix dry ingredients</li>
  <li>Add wet ingredients</li>
  <li>Bake for 25 minutes</li>
</ol>
```

### List Attributes

```html
<ol start="5" reversed type="A">
  <li>Item five</li>
  <li>Item six</li>
</ol>
```

| Attribute | Values | Purpose |
|-----------|--------|---------|
| `start` | number | Starting number |
| `reversed` | boolean | Count down |
| `type` | `1`, `A`, `a`, `I`, `i` | Marker style |

---

## Definition Lists

For term–definition pairs (glossaries, metadata):

```html
<dl>
  <dt>HTML</dt>
  <dd>HyperText Markup Language — structures web content.</dd>

  <dt>CSS</dt>
  <dd>Cascading Style Sheets — styles web content.</dd>
</dl>
```

---

## Nested Lists

```html
<ul>
  <li>Fruits
    <ul>
      <li>Apple</li>
      <li>Banana</li>
    </ul>
  </li>
  <li>Vegetables
    <ul>
      <li>Carrot</li>
      <li>Broccoli</li>
    </ul>
  </li>
</ul>
```

Only `<li>` elements should be direct children of `<ul>` or `<ol>`.

---

## Tables — Structure

```html
<table>
  <caption>Monthly Sales — Q1 2025</caption>
  <thead>
    <tr>
      <th scope="col">Month</th>
      <th scope="col">Revenue</th>
      <th scope="col">Units Sold</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">January</th>
      <td>$12,400</td>
      <td>310</td>
    </tr>
    <tr>
      <th scope="row">February</th>
      <td>$15,200</td>
      <td>380</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <th scope="row">Total</th>
      <td colspan="2">$27,600 — 690 units</td>
    </tr>
  </tfoot>
</table>
```

### Table Elements

| Element | Purpose |
|---------|---------|
| `<table>` | Table container |
| `<caption>` | Table title (first child of table) |
| `<thead>` | Header rows |
| `<tbody>` | Body rows |
| `<tfoot>` | Footer rows (totals, summaries) |
| `<tr>` | Table row |
| `<th>` | Header cell — use `scope="col"` or `scope="row"` |
| `<td>` | Data cell |
| `colspan` / `rowspan` | Span multiple columns or rows |

---

## Tables for Layout?

**Never use tables for page layout.** Use CSS Grid or Flexbox instead. Tables are for **tabular data** only.

---

## Examples in This Module

| File | Description |
|------|-------------|
| `examples/06-lists-and-tables/01-lists.html` | ul, ol, dl, nested |
| `examples/06-lists-and-tables/02-recipe.html` | Ordered list in context |
| `examples/06-lists-and-tables/03-data-table.html` | Accessible table |
| `examples/06-lists-and-tables/04-schedule-table.html` | colspan and rowspan |

---

## Key Takeaways

- Choose list type based on **meaning**, not appearance.
- Tables need `<caption>`, proper `<th>` headers, and `scope` for accessibility.
- Nested lists are common in navigation and outlines.

---

## Exercises

See [exercises/06-lists-and-tables.md](../../exercises/06-lists-and-tables.md).

---

## Next Module

Continue to **[Module 07 — Forms & User Input](../07-forms-and-input/README.md)**.
