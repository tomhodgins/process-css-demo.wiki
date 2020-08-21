These CSS extensions work by parsing a CSS stylesheet and processing each top-level rule. If it finds something it's looking for it will either transform the information from CSS into CSS output, or if it's a feature that requires JavaScript at runtime in order to support, it will automatically generate and output all of the runtime information required to support the features used.

## Nesting

This package uses [anesthetic](https://github.com/tomhodgins/anesthetic) to support nesting CSS rules inside custom properties, more info in the [anesthetic README](https://github.com/tomhodgins/anesthetic/blob/master/README.md)

## Custom At-rules

- [`@--reset`](Reset-At-Rule) <sup title="CSS to CSS transformation">**CSS**→**CSS**</sup>
- [`@--variation`](Variation-At-Rule) <sup title="CSS to CSS transformation">**CSS**→**CSS**</sup>
- [`@--element`](Element-Query-At-Rule) <sup title="CSS to JS transformation">**CSS**→**JS**</sup>
- [`@--min-width`](Min-Width-At-Rule) <sup title="CSS to CSS transformation">**CSS**→**CSS**</sup>
- [`@--max-width`](Max-Width-At-Rule) <sup title="CSS to CSS transformation">**CSS**→**CSS**</sup>
- [`@--document`](Document-At-Rule) <sup title="CSS to JS transformation">**CSS**→**JS**</sup>
- [`@--property`](Property-At-Rule) <sup title="CSS to JS transformation">**CSS**→**JS**</sup>
- [`@--important`](Important-At-Rule) <sup title="CSS to CSS transformation">**CSS**→**CSS**</sup>
- [`@--rewrite-selector`](Rewrite-Selector-At-Rule) <sup title="CSS to CSS transformation">**CSS**→**CSS**</sup>
- [`@--custom-units`](Custom-Units-At-Rule) <sup title="CSS to CSS transformation">**CSS**→**CSS**</sup>

## Custom Pseudo-classes

- [`:--self`](Self-Selector)
- [`:--first`](First-Match-Selector) <sup title="CSS to JS transformation">**CSS**→**JS**</sup>
- [`:--last`](Last-Match-Selector) <sup title="CSS to JS transformation">**CSS**→**JS**</sup>
- [`:--has()`](Has-Element-Selector) <sup title="CSS to JS transformation">**CSS**→**JS**</sup>
- [`:--string-match()`](String-Match-Selector) <sup title="CSS to JS transformation">**CSS**→**JS**</sup>
- [`:--regexp-match()`](Regexp-Match-Selector) <sup title="CSS to JS transformation">**CSS**→**JS**</sup>
- [`:--overflowed()`](Overflowed-Content-Selector) <sup title="CSS to JS transformation">**CSS**→**JS**</sup>
- [`:--tag-name()`](Tag-Name-Selector) <sup title="CSS to JS transformation">**CSS**→**JS**</sup>
- [`:--xpath()`](XPath-Selector) <sup title="CSS to JS transformation">**CSS**→**JS**</sup>

## Custom Combinators 

- [`/--previous/`](Previous-Sibling-Combinator) <sup title="CSS to JS transformation">**CSS**→**JS**</sup>
- [`/--elder/`](Elder-Sibling-Combinator) <sup title="CSS to JS transformation">**CSS**→**JS**</sup>
- [`/--parent/`](Parent-Element-Combinator) <sup title="CSS to JS transformation">**CSS**→**JS**</sup>
- [`/--closest/`](Closest-Ancestor-Combinator) <sup title="CSS to JS transformation">**CSS**→**JS**</sup>

## Custom Properties

- [`--clamped-font-size`](Clamped-Font-Size-Property) <sup title="CSS to JS transformation">**CSS**→**JS**</sup>

## Custom Functions

- [`--base64-encode()`](Base64-Encode-Function) <sup title="CSS to CSS transformation">**CSS**→**CSS**</sup>
- [`--svg-encode()`](SVG-Encode-Function) <sup title="CSS to CSS transformation">**CSS**→**CSS**</sup>
- [`--mimic()`](Mimic-Function) <sup title="CSS to JS transformation">**CSS**→**JS**</sup>

## Custom Units

- [`--ew`, `--eh`, `--emin`, `--emax`](Element-Percentage-Units) Element-percentage units <sup title="CSS to JS transformation">**CSS**→**JS**</sup>
- [`--sw`, `--sh`](Scroll-Percentage-Units) Scroll-percentage units <sup title="CSS to JS transformation">**CSS**→**JS**</sup>

## Custom Annotations

- [`!--immutable`](Immutable-Annotation) property values <sup title="CSS to JS transformation">**CSS**→**JS**</sup>