Managing Axes
=============

There are 3 classes for manipulating axis

  * **Axis**, to represent a axis component in a plot
  * **AxisTickManager**, to manage ticks and labels
  * **AxisTransform**, to manage the axis range

## The Axis Component

An axis component represent an axis in a plot. It has visual properties such as line width, tick height, etc. It also has a title element, which group all title related properties.

### Creating and adding a single axis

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

### Creating and adding Multiple axes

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

### Retrieving axes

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

### Removing an axis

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

### Properties of an axis

| property | description |  
|----------|-------------|
| visible  | show/hide the axis |
| color | the color of axis line, ticks and labels |
| fontName/Style/Size/Scale | the font for labels |
| orientation | *read-only* the orientation of this axis after it has been add as a X/Y axis |
| position | the position is a plot, can be `NEGATIVE_SIDE` or `POSITIVE_SIDE` |
| axisLineWidth | the axis line width is pt(1/72 inch) |
| gridLines | show/hide grey lines in corresponding of major ticks of the axis |
| minorGridLines | show/hide grey lines in corresponding of major ticks of the axis |
| tickVisible | the tick mark is shown or not |
| tickSide | the side of the ticks, can be `INWARD`, `OUTWARD` or `BOTH` |
| tickHeight | the height of the major ticks |
| minorTickHeight | the height of the minor ticks |
| tickLineWidth | the line width for ticks and minor ticks |
| labelVisible | show/hide labels |
| labelSide | the size of the labels, can be `INWARD`, `OUTWARD` |
| labelOrientation | the orientation of the labels, can be `HORIZONTAL`, `VERTICAL` |
| labelColor | the color of the labels |

### Properties of an axis title

| property | description |  
|----------|-------------|
| visible  | show/hide the axis title |
| color | the color of the title text |
| fontName  | the font name of the title text |
| fontStyle | the font style of the title text |
| fontSize | the font size of the title text |
| fontScale | the scale apply to the font size of axis when font size of title is `NaN` |
| text | the title text |


## Managing Axis Ticks

Every axis has an axis tick manager. The tick values and labels can be managed with AxisTickManager.

