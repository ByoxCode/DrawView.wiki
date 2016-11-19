## Configue
You can configure your DrawView from layout or directly from java code.

For configuring from layout, use a custom attributes.

``` app:dv_draw_alpha="255" ``` : the transparency of the draw color

``` app:dv_draw_anti_alias="true" ``` : use the anti alias value for the draw

``` app:dv_draw_color="@color/colorAccent" ``` : the color using for the draw

``` app:dv_draw_corners="round" ``` : the corners of the line we are drawing. This value can be **_butt,_** **_round,_** or **_square._**

``` app:dv_draw_dither="true" ``` : use the dither value for the draw

``` app:dv_draw_font_family="default_font" ``` : the font family used for draw the text. This value can be **_default_font,_** **_monospace,_** **_sans_serif,_** or **_serif._**

``` app:dv_draw_font_size="12" ``` : the font size.

``` app:dv_draw_mode="draw" ``` : defines the draw mode of the view, you can draw, add some text or erase the current content. This value can be **_draw,_** **_text,_** or **_eraser,_**.

``` app:dv_draw_style="stroke" ``` : defines the draw style of the view, you can draw with a fill style, with a stroke  or with a combination of both. This value can be **_fill,_** **_fill_stroke,_** or **_stroke._**

``` app:dv_draw_tool="pen" ``` : defines the draw tool that be used for draw. This value can be **_pen,_** **_line,_** **_rectangle,_** or **_circle._**

``` app:dv_draw_width="4" ``` : The current with of the draw.

## From java code

Or if you prefer, assign the values using java methods.

```java 
mDrawView.setDrawColor(newPaint.getColor())
         .setPaintStyle(newPaint.getStyle())
         .setDither(newPaint.isDither())
         .setDrawWidth((int) newPaint.getStrokeWidth())
         .setDrawAlpha(newPaint.getAlpha())
         .setAntiAlias(newPaint.isAntiAlias())
         .setLineCap(newPaint.getStrokeCap())
         .setFontFamily(newPaint.getTypeface())
         .setFontSize(newPaint.getTextSize());
 ```

I use a new Paint instance and read all the attributes from that, but you can assign it directly.