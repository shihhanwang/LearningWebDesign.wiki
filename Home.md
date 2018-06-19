Welcome to the Practice Learning Web Design wiki!

### External style sheets

#### Using the link element
```
<head>
  <link rel="stylesheet" href="/path/stylesheet.css">
</head>
```
#### Importing with @import
```
<head>
  <style>
    @import url("/path/stylesheet.css")
  </style>
</head>
```

#### Import to specific media types (such as screen, print, or projection)
ex. used only when the document is printed
```
 @import url("/path/stylesheet.css") print;
```
ex. to serve a special style sheet just for small devices
```
 @import url("/path/stylesheet.css") screen and (max-width: 320px;);
```
