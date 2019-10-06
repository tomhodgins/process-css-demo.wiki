A custom selector that allows authors to target previous sibling elements of another element that match a selector. This is like the following sibling combinator `~`, except in the other direction.

```enbf
<target> /--previous/ <sibling> { <list of declarations> }
```

- `<target>` is a CSS selector showing where the start the sibling comparison
- `<sibling>` is an optional CSS selector to filter previous siblings. The missing value default for this is `*` which will match all previous siblings

## Usage

If you had a `<li class=target>` in a list of `<li>` elements and you wanted to target all `<li>` elements before that `<li class=target>` you could write a selector like:

```css
.target /--previous/ {
  background: lime;
}
```

However, if you only wanted to target those previous sibling elements with 