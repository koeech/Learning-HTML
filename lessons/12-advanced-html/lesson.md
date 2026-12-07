# 12. Advanced HTML features

## Learning objectives
- Use data attributes without replacing semantic content.
- Recognize native disclosure and advanced form elements.
- Explain the difference between SVG and canvas.
- Use responsive image sources and embedded content responsibly.

## Prerequisites
Complete [SEO and metadata](../11-seo-and-metadata/lesson.md).

## Topic explanation
HTML includes features for disclosure (`details`/`summary`), structured form choices (`datalist`), progress (`progress`), scalar measurement (`meter`), custom data (`data-*`), and graphics (`svg`, `canvas`). Use each only when its semantics fit. Canvas pixels do not expose drawn text as document content; provide an accessible alternative. Inline SVG has a navigable graphics tree; give informative SVG an accessible name.

## Syntax
See [native-disclosure.html](../../examples/advanced/64-native-disclosure.html), [data-attributes.html](../../examples/advanced/68-data-attributes.html), and [svg-basics.html](../../examples/advanced/69-svg-basics.html).

## Examples
Explore responsive image, picture, dialog, progress, meter, SVG, and canvas examples in the advanced category.

## Common mistakes
- Treating `data-*` as a user-visible description or security boundary.
- Using `meter` for task completion or `progress` for a measurement.
- Assuming canvas drawings are automatically accessible.

## Best practices
Prefer built-in browser behavior when it matches the need; test the target browsers and provide alternatives for meaningful content.

## Accessibility notes
Native disclosure and form controls usually provide keyboard behavior. Canvas and custom interactions need deliberate accessible names, alternatives, and testing.

## SEO notes
Keep important information as real document text. Content drawn only into canvas may not be available like ordinary HTML content.

## Practice exercise
Complete [Exercise 12](../../exercises/advanced/lesson-12.md): combine native disclosure, progress, data attributes, and an accessible graphic alternative.

## Challenge exercise
Create a responsive image using `picture` with a text alternative and intrinsic dimensions.

## Mini quiz
1. What is `data-*` for?
2. Which element represents task completion progress?
3. Why does meaningful canvas content need an alternative?

Check your answers in [Quiz 7](../../quizzes/quiz-07.md).

## Summary
Advanced features are most useful when they preserve native meaning and provide fallbacks.

## Next lesson
Continue to the [Final capstone](../13-final-capstone/lesson.md).
