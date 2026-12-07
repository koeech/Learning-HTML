# 4. Lists

## Learning objectives
- Choose unordered, ordered, or description lists.
- Nest list items without breaking the document structure.

## Prerequisites
Complete [Text and formatting](../03-text-formatting/lesson.md).

## Topic explanation
Use `ul` when order is not important, `ol` when sequence matters, and `dl` for name/value or term/description relationships. Each `li` belongs inside `ul` or `ol`; description lists use `dt` and `dd`.

## Syntax
`<ol><li>Plan</li><li>Build</li></ol>`

## Examples
Open [unordered-list.html](../../examples/beginner/10-unordered-list.html) and related list examples.

## Common mistakes
- Using list elements only to create indentation.
- Placing an `li` directly in `body`.
- Choosing an ordered list when the order has no meaning.

## Best practices
Use lists for real groups of related items. Keep nested lists inside the relevant list item.

## Accessibility notes
Native list elements expose the number and relationships of items to assistive technology.

## SEO notes
Lists can make grouped information easier to scan; use them because the content is a list, not as a ranking trick.

## Practice exercise
Complete [Exercise 04](../../exercises/beginner/lesson-04.md): make a packing list, a numbered procedure, and a short glossary.

## Challenge exercise
Create a glossary with at least three terms using `dl`, `dt`, and `dd`.

## Mini quiz
1. Which list is right when sequence matters?
2. What element contains a description-list term?
3. Can an `li` be a direct child of `body`?

Check your answers in [Quiz 2](../../quizzes/quiz-02.md).

## Summary
Use list semantics to make relationships and ordering clear.

## Next lesson
Continue to [Links](../05-links/lesson.md).
