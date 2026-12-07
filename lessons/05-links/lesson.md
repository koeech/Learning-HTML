# 5. Links

## Learning objectives
- Create links to pages, files, email addresses, and page fragments.
- Write link text that describes its destination.
- Distinguish navigation links from action buttons.

## Prerequisites
Complete [Lists](../04-lists/lesson.md).

## Topic explanation
An anchor with `href` navigates to a URL. Relative URLs point within a site; absolute URLs include a full URL. A fragment such as `#schedule` targets an element whose ID is `schedule`. Use `mailto:` for email links only when appropriate.

## Syntax
`<a href="about.html">About our program</a>`

## Examples
Explore [basic-links.html](../../examples/beginner/14-basic-links.html) and the navigation examples in intermediate and real-world folders.

## Common mistakes
- Writing vague link text such as “click here”.
- Using an anchor with no meaningful `href` as a button.
- Forgetting to make fragment IDs unique.

## Best practices
Make the destination clear from link text. For links that open a new browsing context, tell users and use an appropriate `rel` value.

## Accessibility notes
Links should work with keyboard activation and have understandable names. A list of links read out of context should still make sense.

## SEO notes
Descriptive link text gives readers context about the destination. Avoid manipulative keyword-heavy links.

## Practice exercise
Complete [Exercise 05](../../exercises/intermediate/lesson-05.md): create a page with internal section links, a local page link, and an external reference.

## Challenge exercise
Build a small two-page site with consistent navigation and a clear current-page indication in text.

## Mini quiz
1. Which attribute provides a link destination?
2. How does a fragment link find its target?
3. What is the semantic difference between a link and a button?

Check your answers in [Quiz 3](../../quizzes/quiz-03.md).

## Summary
Links navigate; clear destinations and meaningful names make that navigation usable.

## Next lesson
Continue to [Images and media](../06-images-and-media/lesson.md).
