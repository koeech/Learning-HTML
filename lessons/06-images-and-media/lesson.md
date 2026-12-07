# 6. Images and media

## Learning objectives
- Add images with appropriate alternative text and dimensions.
- Choose responsive image sources when multiple sizes are available.
- Embed audio, video, and external content with usable alternatives.

## Prerequisites
Complete [Links](../05-links/lesson.md).

## Topic explanation
`img` embeds an image. Its `alt` describes the information or function conveyed by that image; use empty alt for purely decorative images. `picture` and `source` can offer alternatives by format or media condition. `audio` and `video` can provide controls and fallback text. An `iframe` embeds another page, so give it a descriptive `title` and consider privacy and performance.

## Syntax
`<img src="images/garden.jpg" alt="Rows of herbs in a community garden" width="800" height="500">`

## Examples
See [image-alt-text.html](../../examples/intermediate/27-image-alt-text.html), [audio-controls.html](../../examples/intermediate/28-audio-controls.html), [video-captions.html](../../examples/intermediate/29-video-captions.html), and [responsive-picture.html](../../examples/advanced/52-responsive-picture.html).

## Common mistakes
- Using filenames as alternative text.
- Omitting `alt` entirely.
- Autoplaying audio or video without user control.
- Embedding third-party content without explaining its purpose.

## Best practices
Set intrinsic width and height when known to reduce layout shifts. Lazy-load below-the-fold images, not the primary above-the-fold image by default.

## Accessibility notes
Provide captions or transcripts for media where needed. An iframe title should identify its content.

## SEO notes
Accurate alternatives help when images cannot be seen and provide context; do not stuff them with keywords.

## Practice exercise
Complete [Exercise 06](../../exercises/intermediate/lesson-06.md): create a gallery with informative and decorative images, then add media controls and a transcript fallback.

## Challenge exercise
Write a `picture` example with a modern format source and a conventional fallback.

## Mini quiz
1. What should decorative image alt text be?
2. What does `controls` do for media?
3. Why should an iframe have a title?

Check your answers in [Quiz 3](../../quizzes/quiz-03.md).

## Summary
Media should have appropriate text alternatives, controls, and context.

## Next lesson
Continue to [Tables](../07-tables/lesson.md).
