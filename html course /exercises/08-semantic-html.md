# Exercises — Module 08: Semantic HTML

---

## Exercise 1: Refactor to Semantic HTML

Take one of your earlier pages and refactor it to use:

- [ ] `<header>`, `<nav>`, `<main>`, `<footer>`
- [ ] `<section>` with headings (not divs)
- [ ] `<article>` if there's standalone content

---

## Exercise 2: News Page

Create `news.html` with two `<article>` elements, each containing:

- [ ] Its own `<header>` with title and `<time datetime="...">`
- [ ] Body content in `<section>` elements
- [ ] An `<aside>` with related links

---

## Exercise 3: Identify Non-Semantic Markup

Look at this structure and rewrite it semantically:

```html
<div class="header">...</div>
<div class="menu">...</div>
<div class="content">...</div>
<div class="sidebar">...</div>
<div class="footer">...</div>
```

---

## Self-Check

- [ ] Exactly one `<main>` per page
- [ ] `<main>` is not nested inside other landmarks
- [ ] Every `<section>` has a heading

---

## Bonus

Add an `<address>` element in the footer with a mailto link.
