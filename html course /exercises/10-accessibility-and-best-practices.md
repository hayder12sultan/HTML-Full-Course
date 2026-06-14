# Exercises — Module 10: Accessibility & Best Practices

---

## Exercise 1: Accessibility Audit

Pick any page you built and check:

- [ ] Page has `lang` attribute
- [ ] Unique `<title>`
- [ ] One `<h1>`, logical heading order
- [ ] All images have alt text
- [ ] All form inputs have labels
- [ ] Link text is descriptive
- [ ] Skip link to main content

Fix any issues you find.

---

## Exercise 2: Keyboard Test

Navigate your page using only the **Tab** key:

- Can you reach every link and button?
- Is focus visible?
- Does the skip link work?

Document any problems and fix them.

---

## Exercise 3: Validate HTML

Submit your best page to [validator.w3.org](https://validator.w3.org/):

- [ ] Zero errors (warnings are okay to review)
- [ ] Fix any unclosed tags or invalid nesting

---

## Exercise 4: Code Quality

Review your files for:

- [ ] Consistent 2-space indentation
- [ ] Lowercase filenames with hyphens
- [ ] No inline `style` attributes (except where lesson examples use them)
- [ ] Helpful comments where logic isn't obvious

---

## Self-Check

- [ ] Page passes W3C validation
- [ ] Skip link appears on first Tab press
- [ ] No `<div>` used where semantic element fits

---

## Bonus

Add `aria-describedby` to a form field linking to help text, following the pattern in `examples/10-accessibility-and-best-practices/02-aria-patterns.html`.
