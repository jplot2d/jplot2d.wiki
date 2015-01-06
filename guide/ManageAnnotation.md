Managing annotations
====================

There are several kind of annotations can be created

 * __symbol annotation__ A point annotation with a symbol and a text string.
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

## Setting an annotation visible/invisible

An annotation can be set invisible or visible.

Java
```java
// invisble
annotation.setVisible(false);
// visible
annotation.setVisible(true);
```

Jython
```python
# invisible
annotation.visible = 0
# visible
annotation.visible = 1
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
