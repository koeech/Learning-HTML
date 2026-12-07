# Forms cheat sheet

```html
<form action="/subscribe" method="post">
  <label for="email">Email address</label>
  <input id="email" name="email" type="email" autocomplete="email" required>
  <button type="submit">Subscribe</button>
</form>
```

- Every successful control needs a meaningful `name`.
- Connect visible labels using matching `for` and `id`, or nest the control in its label.
- Use `fieldset` and `legend` for related groups such as radio choices.
- Choose the input `type` that matches the data; use `autocomplete` where helpful.
- Native constraints (`required`, `min`, `max`, `pattern`) help, but server-side validation is still required.
- Use `button type="button"` for non-submit buttons inside a form.
- Never rely on placeholder text as the only label.
