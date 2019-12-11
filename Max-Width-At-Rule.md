A simple shorthand for writing a media query for `@media (max-width: ) {}` as `@--min-max {}` instead.

## Syntax

```ebnf
@--max-width <mf-value> { <list of css rules> }
```

- `<mf-value>` is a valid CSS media feature value, one of `<number>`, `<dimension>`, `<ident>`, `<ratio>`
- `<list of css rules>` is a list of CSS rules to be added to the CSS output, using the selector `:--self` as a placeholder to represent each matching element in the page

## Usage

The following max-width query would apply to the page when the viewport is narrower than 500px:

### Input
 
```css
@--max-width 500px {
  a {
    color: red;
  }
}
```

### Output

```css
@media (max-width: 500px) {
  a {
    color: red;
  }
}
```