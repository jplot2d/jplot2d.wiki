Managing Layers
===============

A layer defines a viewport to show graphs and annotations.
It associate with an x-axis and a y-axis to controll the viewport. In precisely, it associate with an X AxisTransform and a Y AxisTrasform.

## Creating a layer

Java

```java
ElementFactory factory = ElementFactory.getInstance();

Layer layer = factory.createLayer();
```

Jython

```python
layer = layer()
```

## Adding a layer to a plot

When adding a layer to a plot, the associated x AxisTransform and y AxisTrasform must be given as arguments, and they **must already exist** in the plot (by adding the x axis and y axis object).

Java

```java
// The xaxis and yaxis must have been added to the plot
plot.addLayer(layer, xaxis.getTickManager().getAxisTransform(), yaxis.getTickManager().getAxisTransform());
```

Jython

```python
# The xaxis and yaxis must have been added to the plot
plot.addLayer(layer, xaxis.tickManager.axisTransform, yaxis.tickManager.axisTransform);
```

For easily associate the x/y AxisTransform, supplying the x/y axis is acceptable.

Java

```java
// The xaxis and yaxis must have been added to the plot
plot.addLayer(layer, xaxis, yaxis);
```

Jython

```python
# The xaxis and yaxis must have been added to the plot
plot.addLayer(layer, xaxis, yaxis);
```

## Retrieving layers from a plot

All layers can be retrieved from a plot.

Java

```java
Layer[] layers = plot.getLayers();
```

Jython

```python
layers = plot.layers
```

A single layer can be retrieved from a plot by its index.

Java

```java
Layer layer = plot.getLayer(index);
```

Jython

```python
layer = plot.getLayer(index)
```

## Setting a layer visible/invisible

A layer can be set invisible or visible.

Java

```java
// invisble
layer.setVisible(false);
// visible
layer.setVisible(true);
```

Jython

```python
# invisible
layer.visible = 0
# visible
layer.visible = 1
```

## Removing a layer

A layer can be removed from a plot.

Java

```java
plot.removeLayer(layer)
```

Jython

```python
plot.removeLayer(layer)
```