A custom combinator that allows authors to target the parent element of elements matching a CSS selector

```enbf
<target> /--parent/ { <list of declarations> }
```

- `<target>` is a CSS selector matching the direct child of the element you wish to target

## Usage

If you have HTML like this:

```html
<label>
  <div>Enter a valid email</div>
  <input type=email required>
</label>
```

And you wanted to style the background of the `<label>` based on the `<input>` element's validity status, you could write a selector like this

```css
:invalid /--parent/ {
  background: pink;
}
:valid /--parent/ {
  background: lightgreen;
}
```

## More Info

- This feature automatically uses [jsincss-parent-selector](https://github.com/tomhodgins/jsincss-parent-selector) plugin for support in the browser.