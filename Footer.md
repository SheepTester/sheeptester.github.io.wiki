People seem to like the material design footer in [UGWA](https://orbiit.github.io/gunn-web-app/) so I made it easier for people to steal.

# Linking stuff
You need to link some stuff to your HTML file. Copypaste this into the `<head>` of your HTML:
```html
<link rel="stylesheet" href="https://sheeptester.github.io/javascripts/footer.css"/>
<script src="https://sheeptester.github.io/javascripts/footer.js" charset="utf-8"></script>
```
If you haven't already, you should probably make your website not be ultra-zoomed out on mobile devices by putting this into the `<head>` as well:
```html
<meta name="viewport" content="width=device-width, initial-scale=1"/>
```

# Footer elements
To add the actual footer, put this into the `<body>` of your HTML:
```html
<div id="footer">
  <ul>
    
  </ul>
</div>
```
Between the `<ul>` tags, you can add each item you'd like to have in your footer. Replace the text in all caps (`ID`, `MATERIAL_ICON_NAME`, and `LABEL_TEXT`) with whatever you want. You can find material icons [here](https://material.io/icons/):
```html
<li id="ID" tabindex="0"><i class="material-icons">MATERIAL_ICON_NAME</i><span>LABEL_TEXT</span></li>
```
Also, add this into the `<body>` for each footer item with the same `ID`. The `CONTENT` can be whatever HTML you'd like to have for each section:
```html
<div class="section ID">
  CONTENT
</div>
```