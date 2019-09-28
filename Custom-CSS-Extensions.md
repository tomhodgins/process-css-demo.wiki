These CSS extensions work by parsing a CSS stylesheet and processing each top-level rule. If it finds something it's looking for it will either transform the information from CSS into CSS output, or if it's a feature that requires JavaScript at runtime in order to support, it will automatically generate and output all of the runtime information required to support the features used.

## Custom At-rules

- [`@--reset`](Reset-At-Rule) <sup>CSS→CSS</sup>
- [`@--variation`](Variation-At-Rule)
- [`@--element`](Element-Query-At-Rule)
- [`@--document`](Document-At-Rule)
- [`@--important`](Important-At-Rule)

## Custom selectors

- [`:--self`](Self-Selector)

## Custom Properties

- [`--clamped-font-size`](Clamped-Font-Size-Property)

## Custom Functions

- [`--base64-encode()`](Base64-Encode-Function)
- [`--svg-encode()`](SVG-Encode-Function)

## Custom Units

- [`--ew`, `--eh`, `--emin`, `--emax`](Element-Percentage-Units)
- [`--sw`, `--sh`](Scroll-Percentage-Units)