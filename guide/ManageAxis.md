Managing Axes
=============

## Creating and adding axes

### Single axis

A single x axis or y axis can be created.

Java
```java
ElementFactory factory = ElementFactory.getInstance();

Axis xaxis = factory.createAxis();
Axis yaxis = factory.createAxis();

// setting an axis transform to LOGARITHMIC
xaxis.getTickManager().getAxisTransform().setTransform(TransformType.LOGARITHMIC);
```

Jython
```python
xaxis = axis()
yaxis = axis()
```

In python, when creating an axis, some axis properties can be set at the same time.
```python
xaxis = axis(transform=LOGARITHMIC, range=(0.01, 100), tickSide=AxisTickSide.OUTWARD)
yaxis = axis(range=(0, 5.2), tickSide=AxisTickSide.OUTWARD, tickInterval=1, autoMinorTicks=0)
```

#### Adding an axis to a plot

Java
```java
p.addXAxis(xaxis);
p.addYAxis(yaxis);
```

Jython
```python
p.addXAxis(xaxis)
p.addYAxis(yaxis)
```

### Multiple axes

In some case, you may want 2 x-axes and 2 y-axes to box the plot contents. In this senario, 2 x-axes or y-axes can be created and added together. The created 2 x-axes share the same tickManager. And so the 2 y-axes.

Java
```java
ElementFactory factory = ElementFactory.getInstance();

Axis xaxes = factory.createAxes(2);
Axis yaxes = factory.createAxes(2);

// setting an axis transform to LOGARITHMIC
xaxes[0].getTickManager().getAxisTransform().setTransform(TransformType.LOGARITHMIC);
```

Jython
```python
xaxes = axes(2)
yaxes = axes(2)
```

In python, when creating axes, some axis properties can be set at the same time.
```python
xaxes = axes(2, tickSide=AxisTickSide.OUTWARD, range=(0.8, 2.2))
yaxes = axes(2, range=(0, 5.2), tickSide=AxisTickSide.OUTWARD, tickInterval=1, autoMinorTicks=0)
```

#### Adding axes to a plot

Java
```java
p.addXAxes(xaxes);
p.addYAxes(yaxes);
```

Jython
```python
p.addXAxes(xaxes)
p.addYAxes(yaxes)
```

## Retrieving axes

All x/y axes can be retrieved from a plot

Java
```java
Axis[] xaxes = p.getXAxes();
Axis[] yaxes = p.getYAxes();
```

Jython
```python
xaxes = p.XAxes
yaxes = p.YAxes
```

A single axis can be retrieved by its index

Java
```java
Axis xaxis = p.getXaxis(index)
Axis yaxis = p.getYaxis(index)
```

Jython
```python
xaxis = p.getXaxis(index)
yaxis = p.getYaxis(index)
```

## Setting an axis visible/invisible

An axis can be set invisible or visible

Java
```java
// invisble
axis.setVisible(false);
// visible
axis.setVisible(true);
```

Jython
```python
# invisible
axis.visible = 0
# visible
axis.visible = 1
```

## Removing an axis

An axis can be removed from a plot. If the axis is referenced by a layer, an IllegalStateException will be thrown.

Java
```java
plot.removeXAxis(axis)
plot.removeYAxis(axis)
```

Jython
```python
plot.removeXAxis(axis)
plot.removeYAxis(axis)
```
