# HTML attributes cheat sheet

| Attribute | Common use |
|---|---|
| `id` | Unique identifier in a document; useful for fragment links and label targets. |
| `class` | Reusable classification, often targeted by CSS or scripts. |
| `href` | Destination of a link or linked resource. |
| `src` | Resource URL for media such as images. |
| `alt` | Text alternative for an image; empty for decorative images. |
| `lang` | Language of the document or a passage. |
| `title` | Advisory text; do not use as the only accessible name or instruction. |
| `name`, `value` | Form field submission name and value. |
| `type` | Input or button behavior. |
| `for` | Connects a label to a control's `id`. |
| `required`, `disabled`, `checked`, `multiple` | Boolean attributes; presence enables them. |
| `min`, `max`, `step`, `minlength`, `maxlength`, `pattern` | Native form constraints; explain requirements to users. |
| `loading`, `width`, `height` | Image loading behavior and dimensions. |
| `target`, `rel` | Link browsing context and relationship. |
| `data-*` | Custom data exposed through the DOM; not a substitute for semantics. |
| `aria-*` | Accessibility API properties/states; use only when native HTML is insufficient. |

Quote attribute values consistently. IDs must be unique. Do not invent non-standard attributes for application data; use `data-*`.
