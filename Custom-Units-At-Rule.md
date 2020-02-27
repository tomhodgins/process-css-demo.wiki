A custom at-rule that allows CSS authors to define ahead-of-time optimized CSS units in their stylesheets.

Authors can use a `@--custom-units` at-rule with a declaration list of custom properties inside, each with a single dimension as their value. Then CSS authors may use the name of the custom unit as the unit part of a dimension token, and the units will be transformed during output to multiples of the dimension declared in the `@--custom-units` rule:

## Syntax

```ebnf
@--custom-units { <declaration-list> }
```

- `<declaration-list>` is a list of custom properties (starting with `--`) with a single dimension value

## Usage

This would define a custom unit named `--example` to be 2 inches big:

```css
@--custom-units {
  --example: 2in;
}
```

If, later in the same stylesheet we had used it in a value like this:

```css
.demo {
  width: 3--example;
}
```

The resulting output would be:

```css
.demo {
  width: 6in;
}
```

## More Info

- Check out the [<dimension> token](https://drafts.csswg.org/css-syntax-3/#ref-for-typedef-dimension-token%E2%91%A2) in the CSS syntax spec.