Managing Annotations
====================

There are several kind of annotations can be created

 * __symbol annotation__ A point annotation with a symbol and a text string.
   * __coordinate annotation__ A symbol annotation, the text always show its coordinates.
 * __horizontal line annotation__ A horizontal line annotation to highlight a value.
 * __vertical line annotation__ A vertical line annotation to highlight a value.
 * __horizontal strip annotation__ A horizontal strip annotation to highlight a range.
 * __vertical strip annotation__ A vertical strip annotation to highlight a range.
 * __rectangle annotation__ A rectangle annotation to highlight a area.

## Creating an annotation

Java

```java
ElementFactory ef = ElementFactory.getInstance();
// symbol annotation
Annotation ann0 = ef.createSymbolAnnotation(x, y, "text annotation")
// horizontal line annotation
Annotation ann1 = ef.createHLineAnnotation(y)
// horizontal strip annotation
Annotation ann2 = ef.createHStripAnnotation(y1, y2)
```

Jython

```python
# symbol annotation
ann0 = symbolannotation(x,y,'text annotation')
# horizontal line annotation
ann1 = hlineannotation(y)
# horizontal strip annotation
ann2 = hstripannotation(y1,y2)
```

## Adding an annotation to a layer

Java

```java
layer.addAnnotation(annotation)
```

Jython

```python
layer.addAnnotation(annotation)
```

## Retrieving annotations from a layer

All annotations can be retrieved from a layer.

Java

```java
Annotation[] annotations = layer.getAnnotations();
```

Jython

```python
annotations = layer.annotations
```

A single annotation can be retrieved from a layer by its index.

Java

```java
Annotation annotation = layer.getAnnotation(index);
```

Jython

```python
annotation = layer.getAnnotation(index)
```

## Removing an annotation

An annotation can be removed from a layer.

Java

```java
layer.removeAnnotation(annotation)
```

Jython

```python
layer.removeAnnotation(annotation)
```

## Properties

### Common properties for all kind of annotations

| property | description |  
|----------|-------------|
__visible__ | show/hide the annotation
__movable__ | controll if the annotation is movable by mouse dragging. By default, a annotation is movable.

### Properties of SymbolAnnotation

| property | description |  
|----------|-------------|
__valuePoint__ | the x,y coordinate locate in layer's world coordinate system.
__symbolShape__ | the symbol shape of this annotation. Can be `null`.
__symbolSize__ | the symbol size of this annotation in pt (1/72 inch). The default size is `NaN`, means to derive size by __symbolScale__.
__symbolScale__ | the scale apply to effective font size to derive symbol size when symbol size is `NaN`. The default scale is `1`.
__angle__ | the rotation angle of the text. The angle start to count from horizontal direction and grow in counter-clock wise direction.
__textOffsetFactorX__ | the X offset factor of text. The offset is relative to the base point of this annotation. The factor apply to the half size of symbol. The default value is `1.25`.
__textOffsetFactorY__ | the Y offset factor of text. The offset is relative to the base point of this annotation. The factor apply to the half size of symbol. The default value is `0`.
__text__ | the text to be displayed. The text can be multi-line, splited by \n. The string of every line can be in TeX-like syntax. 
__HAlign__ | the horizontal alignment. The alignment can be `LEFT`, `CENTER`, or `RIGHT`. The default value is `LEFT`.
__VAlign__ | the vertical alignment. The alignment can be `TOP`, `MIDDLE`, or `BOTTOM`. The default value is `MIDDLE`.
__color__ | the color for symbol and text. The default color is `null`, means to inherate the color from its parent.
__fontName__ __fontStyle__<br/>__fontSize__ __fontScale__ | the font for the text

### Properties of HLineAnnotation/VLineAnnotation

| property | description |  
|----------|-------------|
__value__ | the value to be highlighted
__stroke__ | the `BasicStroke` to be used to draw the annotation line. The line width of default stroke is `1.0`.
__color__ | the line color. The default color is `null`, means to inherate the color from its parent.

### Properties of HStripAnnotation/VStripAnnotation

| property | description |  
|----------|-------------|
__valueRange__ | the value range to be highlighted
__fillPaint__ | the paint to be used to fill the area. The default paint is RGBA(192,192,192,128)

### Properties of RectangleAnnotation

| property | description |  
|----------|-------------|
__XValueRange__ | the x value range to be highlighted
__YValueRange__ | the y value range to be highlighted
__fillPaint__ | the paint to be used to fill the area. The default paint is RGBA(192,192,192,128)