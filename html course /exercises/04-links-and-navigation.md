# Exercises — Module 04: Links & Navigation

---

## Exercise 1: Link Collection Page

Create `links.html` with at least five links:

- [ ] One external link (opens in new tab with proper `rel`)
- [ ] One link to another file you created
- [ ] One anchor link to a section on the same page
- [ ] One `mailto:` link
- [ ] One link with descriptive text (not "click here")

---

## Exercise 2: Navigation Bar

Add a `<nav>` to all your existing pages with:

- [ ] `<ul>` list of links
- [ ] `aria-label="Main navigation"`
- [ ] `aria-current="page"` on the active link
- [ ] Consistent links across every page

---

## Exercise 3: Fix Bad Link Text

Rewrite these poorly written links:

| Bad | Your improved version |
|-----|----------------------|
| `<a href="report.pdf">Click here</a>` | ? |
| `<a href="/">Home page link</a>` | ? |
| `<a href="https://google.com">Link</a>` | ? |

---

## Self-Check

- [ ] All internal links work when clicked
- [ ] External link has `rel="noopener noreferrer"`
- [ ] Navigation is identical on every page (except `aria-current`)

---

## Bonus

Create a table of contents at the top of a long page linking to each `<h2>` section using `id` attributes.
