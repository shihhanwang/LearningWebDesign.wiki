### width & height & box-sizing(content-box | border-box)
- the default method applies the width and height values to the content box.
- border-box model could be a more intuitive way to size elements, which is cornerstone of responsive design.
- many developers simply set everything to use the border-box, then set all other elements to inherit, like this:
```
html {box-sizing: border-box;}
*, *:before, *:after {box-sizing: inherit;}
```

### overflow
- values: visible(default) | hidden | scroll | auto

### padding(top right bottom left)
- `padding: top right bottom left;`
- `padding: top right/left bottom;` (same value for right and left)
- `padding: top/bottom right/left;`
- `padding: top/bottom/right/lift;` (one value applied to all sides)

### border-style
- `border-style: top right bottom left;` (like padding)

### border-width
- values: length | thin | medium | thick

### outline
- outlines are not calculated in the width of the element box. they just on top, not interfering with anything.
- great tool for checking design. 


### border-radius (shorthand)
- one value provide: applied for all
- two values: (top-left/bottom-right) (top-right/bottom-left);
```
border-radius: 1em 2em;
```
- two values with a slash: (horizontal) / (vertical)
```
border-radius: 60px / 40px;
```

### collapsing margins

- the top and bottom margins of neighboring elements collapse (only the largest value is used).

### box-shadow
- box-shadow: (inset) (to the right) (to the down) (blur) (spread) (color);
- inset => make it look like the element is pressed into the screen.