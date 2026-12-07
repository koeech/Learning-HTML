# Tables cheat sheet

```html
<table>
  <caption>Workshop sessions</caption>
  <thead>
    <tr><th scope="col">Time</th><th scope="col">Topic</th></tr>
  </thead>
  <tbody>
    <tr><th scope="row">09:00</th><td>Document structure</td></tr>
  </tbody>
</table>
```

Use tables only for data with row/column relationships, never for visual layout. Add a useful caption, mark headers with `th`, and use `scope` for simple relationships. For complex tables, design a simpler structure if possible and ensure the header relationships remain understandable.
