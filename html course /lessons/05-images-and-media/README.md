# Module 05 — Images & Media

## Learning Objectives

By the end of this module, you will be able to:

- Embed images with `<img>` and provide meaningful alt text
- Use `<figure>` and `<figcaption>` for images with captions
- Implement responsive images with `<picture>` and `srcset`
- Embed video, audio, and iframes correctly

---

## The Image Element

```html
<img src="assets/photo.jpg" alt="A golden retriever playing fetch in a park" width="600" height="400">
```

| Attribute | Required? | Purpose |
|-----------|-----------|---------|
| `src` | Yes | Path or URL to the image |
| `alt` | Yes* | Text description (*empty `alt=""` for decorative images) |
| `width` / `height` | Recommended | Prevents layout shift while loading |
| `loading` | Optional | `lazy` defers off-screen images |

### Alt Text Guidelines

| Image type | Alt text |
|------------|----------|
| Informative | Describe the content and context |
| Decorative | `alt=""` (screen readers skip it) |
| Functional (icon button) | Describe the action, not the image |
| Complex (chart) | Short alt + longer description nearby |

```html
<!-- Informative -->
<img src="chart.png" alt="Bar chart showing 40% growth in Q3 2025">

<!-- Decorative -->
<img src="divider.svg" alt="" role="presentation">
```

---

## Figure and Caption

```html
<figure>
  <img src="assets/eiffel-tower.jpg" alt="The Eiffel Tower at sunset" width="800" height="600">
  <figcaption>The Eiffel Tower, Paris — Photo by Jane Doe</figcaption>
</figure>
```

Use `<figure>` when the image is referenced in the document flow with an optional caption.

---

## Responsive Images

### srcset for Resolution

```html
<img
  src="photo-800.jpg"
  srcset="photo-400.jpg 400w, photo-800.jpg 800w, photo-1200.jpg 1200w"
  sizes="(max-width: 600px) 100vw, 50vw"
  alt="Mountain landscape at dawn"
>
```

### picture for Art Direction

```html
<picture>
  <source media="(max-width: 600px)" srcset="hero-mobile.jpg">
  <source media="(max-width: 1024px)" srcset="hero-tablet.jpg">
  <img src="hero-desktop.jpg" alt="Team collaborating in a modern office">
</picture>
```

---

## Video

```html
<video controls width="640" height="360" poster="poster.jpg">
  <source src="video.mp4" type="video/mp4">
  <source src="video.webm" type="video/webm">
  <p>Your browser doesn't support HTML video. <a href="video.mp4">Download the video</a>.</p>
</video>
```

Common attributes: `controls`, `autoplay`, `muted`, `loop`, `playsinline`.

---

## Audio

```html
<audio controls>
  <source src="podcast.mp3" type="audio/mpeg">
  <source src="podcast.ogg" type="audio/ogg">
  <p>Download the <a href="podcast.mp3">audio file</a>.</p>
</audio>
```

---

## Embedding External Content (iframe)

```html
<iframe
  src="https://www.openstreetmap.org/export/embed.html?..."
  title="Map showing our office location"
  width="600"
  height="450"
  loading="lazy"
></iframe>
```

Always include a descriptive `title` for accessibility.

---

## Examples in This Module

| File | Description |
|------|-------------|
| `examples/05-images-and-media/01-basic-images.html` | img, alt, figure |
| `examples/05-images-and-media/02-responsive-images.html` | srcset and picture |
| `examples/05-images-and-media/03-video-audio.html` | Media elements |
| `examples/05-images-and-media/04-image-gallery.html` | Gallery with figures |

> **Note:** Examples use placeholder images from `assets/images/`. Replace with your own files as needed.

---

## Key Takeaways

- Never omit `alt` — it is essential for accessibility and SEO.
- Always set `width` and `height` (or aspect-ratio in CSS) to reduce layout shift.
- Provide fallback content inside `<video>` and `<audio>` for unsupported browsers.

---

## Exercises

See [exercises/05-images-and-media.md](../../exercises/05-images-and-media.md).

---

## Next Module

Continue to **[Module 06 — Lists & Tables](../06-lists-and-tables/README.md)**.
