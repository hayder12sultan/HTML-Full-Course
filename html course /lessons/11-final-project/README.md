# Module 11 — Final Project: Personal Portfolio Website

## Learning Objectives

By the end of this project, you will:

- Combine every concept from Modules 01–10
- Build a **multi-page, semantic HTML website**
- Create a portfolio you can extend with CSS and JavaScript later
- Demonstrate professional HTML structure and accessibility

---

## Project Brief

Build a **personal portfolio website** for a fictional or real developer/designer. The site must be HTML-only (minimal inline CSS allowed for layout hints, but focus on structure).

### Required Pages

| Page | File | Content |
|------|------|---------|
| Home | `index.html` | Hero intro, featured projects preview, call-to-action |
| About | `about.html` | Bio, skills list, optional photo |
| Projects | `projects.html` | Project cards with descriptions and links |
| Contact | `contact.html` | Contact form + contact information |

---

## Requirements Checklist

Use this checklist to verify your project before considering it complete:

### Structure & Semantics
- [ ] Valid HTML5 doctype on every page
- [ ] Consistent `<head>` with charset, viewport, unique title, description
- [ ] `<header>`, `<nav>`, `<main>`, `<footer>` on every page
- [ ] One `<h1>` per page; logical heading hierarchy
- [ ] `<article>` or `<section>` for content blocks

### Navigation
- [ ] Same navigation on all pages
- [ ] `aria-current="page"` on active link
- [ ] `aria-label` on `<nav>`
- [ ] Skip link to main content

### Content
- [ ] At least 3 project entries on Projects page
- [ ] Skills shown as a list (ul or dl)
- [ ] At least one image with proper alt text
- [ ] External link with `rel="noopener noreferrer"` if `target="_blank"`

### Forms
- [ ] Contact form with: name, email, subject, message
- [ ] All inputs have associated labels
- [ ] Submit button; appropriate input types and validation

### Accessibility & Quality
- [ ] All images have alt text
- [ ] Form labels linked with `for`/`id`
- [ ] Page validates at validator.w3.org (aim for zero errors)
- [ ] Meaningful link text throughout

---

## Suggested File Structure

```
final-project/
├── starter/              ← Begin here
│   ├── index.html
│   ├── about.html
│   ├── projects.html
│   ├── contact.html
│   └── assets/
│       └── images/
└── solution/             ← Reference after attempting yourself
    ├── index.html
    ├── about.html
    ├── projects.html
    ├── contact.html
    └── assets/
        └── images/
```

Open `final-project/starter/index.html` and build from there.

---

## Design Guidelines (HTML Focus)

Since this is an HTML course, don't worry about visual polish yet. Focus on:

1. **Logical content order** — important info first in `<main>`
2. **Clear headings** — users should scan the outline and understand the page
3. **Descriptive text** — write real copy, not "Lorem ipsum" everywhere
4. **Consistent patterns** — same nav/footer markup on every page

Optional minimal CSS (provided in starter) helps readability but is not the learning goal.

---

## Step-by-Step Build Guide

### Step 1: Plan Your Content

Before coding, write down:

- Your name and tagline (e.g. "Frontend Developer")
- 3–4 sentences for your About bio
- 3 projects with title, description, and tech used
- Contact email and social links

### Step 2: Build the Home Page

Start with `index.html`:

1. Copy the document skeleton from Module 02
2. Add site header with logo/name and navigation
3. Hero section with `<h1>` and intro paragraph
4. Featured projects section (link to full Projects page)
5. Footer with copyright and social links

### Step 3: Replicate Navigation

Copy header/nav/footer to other pages. Update:

- `<title>` and meta description
- `aria-current="page"` on the correct nav link
- Main content area

### Step 4: About Page

- Profile image with alt text
- Bio paragraphs
- Skills as `<ul>` or `<dl>`
- Optional: `<table>` for education/experience timeline

### Step 5: Projects Page

Each project as an `<article>`:

```html
<article>
  <h2>Project Name</h2>
  <p>Description of what you built and why.</p>
  <ul>
    <li>HTML</li>
    <li>CSS</li>
  </ul>
  <p><a href="https://github.com/...">View source</a></p>
</article>
```

### Step 6: Contact Page

Build the form from Module 07. Add:

```html
<address>
  Email: <a href="mailto:you@example.com">you@example.com</a>
</address>
```

### Step 7: Validate and Review

1. Open every page in your browser — click all links
2. Run through the requirements checklist above
3. Validate at https://validator.w3.org/
4. Tab through each page with keyboard only

---

## Extension Ideas (After Completing HTML)

| Add-on | Skill |
|--------|-------|
| CSS styling | Colors, typography, responsive layout |
| CSS Grid/Flexbox | Project card grid |
| JavaScript | Form validation, mobile menu toggle |
| Deploy | GitHub Pages, Netlify, Vercel |

---

## Getting Help

If stuck:

1. Re-read the relevant module lesson
2. Compare with examples in `examples/` folders
3. Check the reference solution in `final-project/solution/` **only after trying yourself**

---

## Congratulations

When your portfolio passes the checklist, you have completed the HTML Fundamentals course. You understand how to structure web content professionally — the essential skill every web developer builds on.

**Share your project, keep learning, and welcome to the web.**
