### float
- It's necessary to specify the width for floated text elements.
- If you want a floated element to start at the top  of the page, it must appear first in the document source.

### some random notes
- nifty attribute selector 
- `img[src*="muffin"]` (any image whose **src** attribute contains the word *muffin*)

### :after (clearfix technique)
ex.html
```
<div id="container">
<p>...</p>
</div>
```
```
p { folat:left; width:44%; }
#container:after { content: " "; display: block; clear:both;}
or
#container:after { float:left; width: 100%; }
```

### shape-outside & shape-margin
- text wrap with `shape-outside` using the transparent areas of the image

### position
- values: static, relative, absolute, fixed
- except static, using top, right, bottom, left to specify posiiton
- once positioning an element, it becomes the new containing block for all the elements it contains.

### z-index
- change the stacking order
- the values do not need to be sequential and they do not relate to anything in particular.
- ex. always ends up on top: assign it a very high value, such as 100 or 1000
- ex. always at the bottom: give it a negative value
