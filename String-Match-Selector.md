This pseudo-class-style selector allows CSS authors to specify a string of text content to match when targeting elements on a page.

```ebnf
<selector>:--string-match(<string>) { <list of declarations> }
```

- `<selector>` is a CSS selector of tags to consider
- `<string>` is a string to match in text content of each tag matching the selector

## Usage

Suppose you had two paragraphs:

```html
<p>This is the intro</p>
<p>This is the next paragraph.</p>
```

You could write a selector to target the first paragraph because it contains the text `intro`:

```css
p:--string-match("intro") {
  background: lime;
}
```