## Reconfigure DrawView attributes

DrawView provides a Paint instance with all the parameters needed for custom drawing. It can be accesible from a method:

```java
mDrawView.getCurrentPaintParams()
```

You can use this instance in a Dialog for reconfigure all attributes, and then, pass the new parametters one by one.

```java
mDrawView.setDrawColor(newPaint.getColor())
         .setPaintStyle(newPaint.getStyle())
         .setDither(newPaint.isDither())
         .setDrawWidth((int) newPaint.getStrokeWidth())
         .setDrawAlpha(newPaint.getAlpha())
         .setAntiAlias(newPaint.isAntiAlias())
         .setLineCap(newPaint.getStrokeCap())
         .setFontFamily(newPaint.getTypeface())
         .setFontSize(fontSize);
```

**_Note:_** As you can see, the only attribute that you can't get from paint instace, is font size.