A custom at rule that rewrites all of the selectors of top-level rules for the CSS added inside of it.

## Syntax

```ebnf
@--rewrite-selector <function list> { <list of css rules> }
```

- `<function list>` is one or more of the following in a comma-separated list: `prefix()`, `suffix()`, `replace()`

## Usage

### prefix()

This function takes a CSS selector and prefixes it to the start of the existing CSS selectors is finds.

```css
@--rewrite-selector prefix(.one) {
  .two {}
}
```

```css
.one.two {}
```

### suffix()

This function takes a CSS selector an affixes the selector onto the end of any CSS selector it finds:

```css
@--rewrite-selector suffix(.two) {
  .one {}
}
```

```css
.one.two {}
```

### replace()

This function takes two strings, a regular expression pattern, and a replacement string and it will create a new regular expression from the first string, and use the second string as the replacement string.

```css
@--rewrite-selector replace('old-theme-name', 'new-theme-name') {
  .old-theme-name nav {}
}
```

```css
.new-theme-name nav {}
```