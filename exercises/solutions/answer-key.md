# Exercise solutions and review notes

These are sample approaches, not the only valid answers. Compare meaning and structure, not exact wording.

## 01 — First page

```html
<h1>Learning to draw</h1>
<p>I practice with a sketchbook after school.</p>
<p>This week I am learning to shade simple shapes.</p>
<ul><li>Pencil</li><li>Paper</li><li>Eraser</li></ul>
```

Add the standard document shell and a descriptive `title`.

## 02 — Document structure

Start each page with `doctype`, `html lang="en"`, UTF-8, viewport, a distinct title, and `body`. A link such as `<a href="activities.html">Club activities</a>` points to a sibling file.

## 03 — Text

Use `strong` for an important warning, `em` for stress, `blockquote` for a longer quotation, and an entity such as `&lt;` or `&amp;` when showing reserved characters.

## 04 — Lists

Use `ul` for unordered supplies, `ol` for ordered steps, `dl` with `dt`/`dd` for glossary terms, and nest a `ul` inside the relevant procedure `li`.

## 05 — Links

Give each section a unique `id` and use `href="#that-id"`. Use descriptive destination text, for example `<a href="https://developer.mozilla.org/en-US/docs/Web/HTML">Read MDN's HTML guide</a>`.

## 06 — Images and media

Use descriptive `alt` for informative images, `alt=""` for decorative ones, and `figure`/`figcaption` for a captioned image. Media should have `controls` and a transcript or fallback link.

## 07 — Tables

Use `caption`, `thead`, `tbody`, `th scope="col"` for days, `th scope="row"` for time slots, and `td` for entries. This is tabular data because values are compared across shared row and column headings.

## 08 — Forms

Associate visible labels with controls, use `type="email"` for email, `fieldset`/`legend` for radio choices, `required` where needed, and names on submitted controls. A real endpoint must validate the data again.

## 09 — Semantic HTML

Use `header`, `nav`, one `main`, `article`, titled `section` elements, a related `aside`, and `footer`. Choose `div` only for a generic grouping with no better semantic fit.

## 10 — Accessibility

Good findings often include an unlabeled field, vague link, skipped heading level, missing image alternative, or keyboard-inaccessible custom control. Fix the source semantics first and retest.

## 11 — SEO and metadata

Write a specific `<title>` and accurate description for the page. A canonical URL is appropriate when a public page has alternate or duplicate URLs; it is not a substitute for redirects or correct publishing configuration.

## 12 — Advanced HTML

Use `details`/`summary` for a short disclosure; `progress` for completion; a named SVG or a textual equivalent for meaningful canvas content. `data-*` is machine-readable application data, not user-facing meaning.

## 13 — Capstone

There is no single correct solution. A complete answer has a valid shell, relevant metadata, semantic regions, clear headings, accessible labels/alternatives, and test evidence. Explain where CSS, JavaScript, or a server would be required.
