# 2. Document structure

## Learning objectives
- Build a complete HTML document.
- Explain the purpose of `head`, `title`, and `body`.
- Set a document language and character encoding.

## Prerequisites
Complete [Lesson 1](../01-introduction/lesson.md).

## Topic explanation
`<!doctype html>` asks browsers to use modern standards mode. The `html` element is the root. Metadata belongs in `head`; visible page content belongs in `body`. A useful `title`, UTF-8 encoding, viewport metadata, and document language are standard foundations.

## Syntax
See [document-shell.html](../../examples/beginner/02-document-shell.html). The expected structure is `doctype`, `html`, `head`, then `body`.

## Examples
Compare [document-shell.html](../../examples/beginner/02-document-shell.html) with the metadata examples in `examples/advanced/`.

## Common mistakes
- Putting visible content such as headings in `head`.
- Omitting a useful title or the language declaration.
- Adding multiple `head` or `body` elements.

## Best practices
Start each page from the same small, valid document shell. Keep metadata relevant and accurate.

## Accessibility notes
The `lang` attribute helps screen readers choose pronunciation rules. Page titles help users identify browser tabs and search results.

## SEO notes
Use a distinct title and a concise, accurate description. The viewport declaration supports mobile browser layout; it does not create responsive styling.

## Practice exercise
Complete [Exercise 02](../../exercises/beginner/lesson-02.md): create a complete page for a local club with `lang`, UTF-8, viewport, title, heading, and paragraph.

## Challenge exercise
Create a second page and link to it with a relative URL. Give both pages distinct titles.

## Mini quiz
1. What is the purpose of `head`?
2. Where does visible page content go?
3. What does `lang="en"` communicate?

Check your answers in [Quiz 1](../../quizzes/quiz-01.md).

## Summary
A predictable document shell makes pages more robust, accessible, and understandable.

## Next lesson
Continue to [Text and formatting](../03-text-formatting/lesson.md).
