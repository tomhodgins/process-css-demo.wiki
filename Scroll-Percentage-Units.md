These units represent a 1% of either an element's `scrollWidth` or `scrollHeight` property.

## Syntax

```enbf
<number><unit>
```

- `<number>` is any number CSS understands
- `<unit>` is one of `--sw`, `--sh`

## Usage

### --sw

The `--sw` unit represents 1% of the element's scroll width, so a dimension like `10--sw` would represent 10% of the element's scroll width:

```css
height: 10--sw;
```

### --sh

The `--sh` unit represents 1% of the element's scroll height, so a dimension like `10--sh` would represent 10% of the element's scroll height:

```css
font-size: 10--sh;
```