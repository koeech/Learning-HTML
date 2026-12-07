# 10. Accessibility

## Learning objectives
- Apply core accessibility practices while authoring HTML.
- Test a page with a keyboard and inspect its structure.
- Use ARIA only when native HTML is insufficient.

## Prerequisites
Complete [Semantic HTML](../09-semantic-html/lesson.md).

## Topic explanation
Accessible HTML allows people with different senses, movement, and cognition to use content. Start with semantic elements, logical headings, labels, useful alternatives, keyboard-operable controls, and clear language. Accessibility is a quality of the whole experience, not a single attribute.

## Syntax
See [accessible-form.html](../../examples/advanced/61-accessible-form.html) and the checklist in [the accessibility cheat sheet](../../cheatsheets/accessibility-cheatsheet.md).

## Examples
Review labeled controls, keyboard-friendly native controls, image alternatives, and table headers throughout the examples.

## Common mistakes
- Adding ARIA roles that contradict native element semantics.
- Hiding instructions in placeholder text or title attributes.
- Using positive `tabindex` values to force a custom order.

## Best practices
Prefer native HTML. Test keyboard interaction, visible focus, zoom, labels, heading order, and alternatives. Automated checks catch only some issues.

## Accessibility notes
Use `aria-*` only to fill a genuine semantic gap. For custom widgets, follow established interaction patterns and test with assistive technology.

## SEO notes
Clear, structured content benefits people first. Avoid treating accessibility features as ranking hacks.

## Practice exercise
Complete [Exercise 10](../../exercises/advanced/lesson-10.md): audit an example using keyboard navigation, zoom, and a review of its structure and names.

## Challenge exercise
Improve a sample page for screen-reader navigation without adding unnecessary ARIA.

## Mini quiz
1. What should you prefer before ARIA?
2. What should decorative image alt be?
3. Do automated accessibility checks find every problem?

Check your answers in [Quiz 5](../../quizzes/quiz-05.md).

## Summary
Semantic, keyboard-friendly markup is a practical foundation for an inclusive web.

## Next lesson
Continue to [SEO and metadata](../11-seo-and-metadata/lesson.md).
