### background-clip
- Values: border-box | padding-box | content-box

### :link vs :visited
- `:link` applies a style to unclicked links
- `:visited` applies a style to links that have already been clicked

### :focus vs :hover vs :active
- `:focus` when the element is selected and ready for input
- `:hover` when the mouse pointer is over the element
- `:active` when the element(such as a link or button) is in the process of being clicked or tapped

### background-repeat
- values: repeat | no-repeat | repeat-x | repeat-y | space | round
- `round` makes the browser squish the background image horizontally and vertically to fit in the background area and even number of times 

### background-position
- values: left | right | center | top | bottom | percentage | length measurement
- keywords are typically used in pairs, if only one keyword provided, the missing one is assumed to be center.
ex.
```
background-position: right; === background-position: right center;
```
- length or percentage values, the horizontal measurement always goes first.
- background edge offsets, ex:
```
background-position: right 50px bottom 25px;
```
### background-attachment
- values: scroll | fixed | local
- `fixed` it stays where it's initially placed, and the text scrolls up over it
### background
- valuse: color image repeat attachment position clip origin size

### Gradients
#### linear-gradient()
- ex1.
```
background-image: linear-gradient(to bottom, purple, black); === linear-gradient(180deg, purple, black);
```
- ex2. (blue begins 50% along gradient line)
```
background-image: linear-gradient(54deg, red, orange, yellow, green, blue 50%);
```

#### radial-gradient()
- shape: circle or ellipse
```
background-image: radial-gradient(circle, purple, black);
```
- size: provide 2 measurements (horizontal vertical)
```
background-image: radial-gradient(200px 80px, purple, black);
```
- position: **at** position
```
background-image: radial-gradient(farthest-side at right bottom, purple, black):
```
#### repeating-linear-gradient() & repeating-radial-gradient()
```
background: repeating-linear-gradient(45deg, lavender, lavender 12px, white 12px, white 24px);
```

