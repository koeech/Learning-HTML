# 9. Semantic HTML

## Learning objectives
- Select landmarks and content elements by their purpose.
- Distinguish `article`, `section`, and generic containers.
- Build a meaningful page outline.

## Prerequisites
Complete [Forms](../08-forms/lesson.md).

## Topic explanation
Semantic elements communicate a region's role. Use `header`, `nav`, `main`, and `footer` for page structure; use `article` for self-contained content and `section` for a thematic group. A `div` remains useful when no semantic element fits. Native semantics support browsers, assistive technology, and maintainers.

## Syntax
See [semantic-article.html](../../examples/advanced/58-semantic-article.html).

## Examples
Compare a blog layout, news story, documentation page, and school homepage in `examples/real-world/`.

## Common mistakes
- Using `section` as a generic styling hook with no theme or heading.
- Adding landmarks everywhere, creating noise instead of navigation.
- Choosing elements based only on default appearance.

## Best practices
Use a clear `main`, meaningful headings, and only the landmarks needed to orient users.

## Accessibility notes
Landmarks provide a quick navigation model. Keep landmark labels unique when multiple instances of a landmark are necessary.

## SEO notes
Semantic structure helps machines interpret content, but does not guarantee ranking or rich results.

## Practice exercise
Complete [Exercise 09](../../exercises/advanced/lesson-09.md): convert a generic outline into a semantic article page.

## Challenge exercise
Design a reusable news story page with a related-content aside and publication time.

## Mini quiz
1. What belongs in `main`?
2. When is `article` appropriate?
3. Is `div` always a mistake?

Check your answers in [Quiz 5](../../quizzes/quiz-05.md).

## Summary
Semantic HTML gives content structure that communicates beyond visual styling.

## Next lesson
Continue to [Accessibility](../10-accessibility/lesson.md).
