# 8. Forms

## Learning objectives
- Build forms with labels, names, and appropriate controls.
- Choose native input types and validation attributes.
- Group related controls and communicate instructions.

## Prerequisites
Complete [Tables](../07-tables/lesson.md).

## Topic explanation
Forms collect user input. A `label` gives a control its accessible name; `name` identifies submitted data. Choose types such as `email`, `date`, or `password` based on purpose. `fieldset` and `legend` group related controls. Native validation improves input quality, but it does not replace server-side validation.

## Syntax
See [contact-form.html](../../examples/intermediate/38-contact-form.html) and [accessible-form.html](../../examples/advanced/61-accessible-form.html).

## Examples
Explore contact, login, registration, search, and preference examples in all categories.

## Common mistakes
- Using placeholder text as the only label.
- Missing `name` on controls expected to submit.
- Using `required="false"` (presence still enables a boolean attribute).
- Assuming browser validation makes input trustworthy.

## Best practices
Use visible labels, concise help text, appropriate autocomplete tokens, and native controls. Explain constraints before submission.

## Accessibility notes
Ensure labels are programmatically associated. Group radio buttons and related checkboxes with fieldset/legend.

## SEO notes
Forms are not a shortcut to search visibility. Give each page a meaningful title and keep public content available outside a form interaction.

## Practice exercise
Complete [Exercise 08](../../exercises/intermediate/lesson-08.md): build a workshop registration form with labels, session choices, and consent.

## Challenge exercise
Create a registration form with fieldsets, consent checkbox, and native constraints that are explained in visible text.

## Mini quiz
1. What does `name` identify?
2. Why is placeholder not a label replacement?
3. Does client-side validation replace server validation?

Check your answers in [Quiz 4](../../quizzes/quiz-04.md).

## Summary
Good forms make purpose and requirements clear before users submit.

## Next lesson
Continue to [Semantic HTML](../09-semantic-html/lesson.md).
