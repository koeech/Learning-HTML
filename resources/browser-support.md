# Browser support and testing

HTML is a web standard, but browser interfaces and newer features can differ.

- Use native, widely supported elements for ordinary content and interaction.
- Check the current support status of newer features on [MDN browser compatibility data](https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Howto/Write_a_compatibility_table).
- Test in more than one browser when your audience or a feature makes that important.
- Do not rely on a browser's default styling as a design system; HTML semantics remain useful when styling changes.
- Keep a usable fallback for optional embedded media and experimental features.
- Validate markup with the [Nu HTML Checker](https://validator.w3.org/nu/), then test the experience with keyboard and assistive technology.

Support changes over time. Check current compatibility information rather than treating a static list as permanent.
