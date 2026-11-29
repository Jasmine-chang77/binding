User: I want the plus to turn into a minus when a reading is open, can you lead me to the exact attribution in MDN

Copilot: Instructions are understood.

Read , lines 95 to 115
Completed with input: {
  "path": "/Users/jasminesmacbook/Developer/Jasmine/binding/styles/style.css",
  "view_range": [
    95,
    115
  ]
}

Search for `details|summary|::after|\[open\]|:open`

Read , line 1 to the end
Completed with input: {
  "path": "/Users/jasminesmacbook/Developer/Jasmine/binding/AGENTS.md",
  "view_range": [
    1,
    -1
  ]
}

Read , lines 82 to 152
Completed with input: {
  "path": "/Users/jasminesmacbook/Developer/Jasmine/binding/styles/style.css",
  "view_range": [
    82,
    152
  ]
}

Search for `<details|<summary|class="readings"|class="reading`

Fetched [https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/details](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/details)
Completed with input: {"url":"https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/details"}

Fetched [https://developer.mozilla.org/en-US/docs/Web/CSS/:open](https://developer.mozilla.org/en-US/docs/Web/CSS/:open)
Completed with input: {"url":"https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:open"}

Instructions are understood. I found the relevant state lives on the `<details>` ancestor, not the `<h2>` itself. The exact MDN attribute is the Boolean `open attribute`.Instructions are understood.

The state belongs to the [`<details>` element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/details#open), because it has an [`open` attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/details#open) while expanded.

To select your heading only when it is open, use the [attribute selector](https://developer.mozilla.org/en-US/docs/Web/CSS/Attribute_selectors) after the existing `.readings h2` rule:

```css
.readings details[open] h2::after {
	content: ' –';
}
```

Your existing rule at `styles/style.css` changes it to `+`, while this new rule changes it to `–` when the `<details>` contains `open`.
