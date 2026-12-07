# 1. Introduction to HTML

## Learning objectives
- Explain HTML's role in a web page.
- Recognize tags, elements, attributes, and text content.
- Save and open a small HTML file.

## Prerequisites
None. Use a plain-text code editor and a browser.

## Topic explanation
HTML (HyperText Markup Language) describes a document's structure and meaning. Elements identify content such as a heading, paragraph, or link. Browsers interpret the markup and build a document tree. HTML is not a programming language and does not, by itself, define a site's visual design or application logic.

## Syntax
Most elements use an opening tag, content, and a closing tag: `<p>Text</p>`. Attributes add information to an opening tag: `<a href="https://example.com/">Visit example</a>`. Some elements, such as `img`, are void elements and have no closing tag.

## Examples
Open [first-page.html](../../examples/beginner/01-first-page.html). Then inspect the other beginner files in `examples/beginner/`; each is a small standalone page.

## Common mistakes
- Treating a tag name and a complete element as the same thing.
- Forgetting a closing tag for elements that require one.
- Using HTML to try to control layout or run calculations.

## Best practices
Use lowercase element names, quote attribute values, indent nested elements, and choose elements by meaning.

## Accessibility notes
Set the page language and use a descriptive title. Structure helps assistive technology expose content usefully.

## SEO notes
A clear page title and meaningful content structure are helpful foundations; they do not guarantee search ranking.

## Practice exercise
Complete [Exercise 01](../../exercises/beginner/lesson-01.md): create `hello.html` with a document title, one level-one heading, and two paragraphs introducing a topic you enjoy.

## Challenge exercise
Add a short list of three things a beginner should know about your topic. Use appropriate list markup.

## Mini quiz
1. What does HTML describe?
2. In `<a href="/about">About</a>`, which part is the attribute?
3. True or false: HTML alone defines a page's visual style.

Check your answers in [Quiz 1](../../quizzes/quiz-01.md).

## Summary
HTML labels and organizes content. Elements provide meaning; attributes configure elements.

## Next lesson
Continue to [Document structure](../02-document-structure/lesson.md).
