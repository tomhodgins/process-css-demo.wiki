A custom pseudo-class-style selector to allow CSS authors the ability to target elements matching an XPath expression.

```enbf
<node>:--xpath(<path>) { <list of declarations> }
```

- `<node>` is a CSS selector matching the elements inside which you want to evaluate the XPath expression, the missing value default for this is `:root` which will look inside the entire document
- `<path>` is an [XPath expression](https://developer.mozilla.org/en-US/docs/Web/XPath) to match elements inside the supplied node

## Usage



## More Info

- This feature automatically uses [jsincss-xpath-selector](https://github.com/tomhodgins/jsincss-xpath-selector) plugin for support in the browser.