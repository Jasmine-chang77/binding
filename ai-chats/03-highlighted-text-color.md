User: What CSS can I use to change the color of text when someone highlights it?

Copilot: Instructions are understood. Use the `::selection` pseudo-element:

```css
::selection {
  color: white;
  background-color: navy;
}
```

`color` changes the selected text; `background-color` changes the highlight behind it.
