Managing Axes
=============

There are 4 classes for manipulating axis

  * __Axis__, to represent a axis component in a plot
  * __AxisTickManager__, to manage ticks and labels
  * __AxisTransform__, to manage the axis range and transform
  * __AxisRangeLockGroup__, to lock the range of axis transforms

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
| __visible__  | show/hide the axis |
| __color__ | the color of axis line, ticks and labels |
| __fontName__ __fontStyle__<br/>__fontSize__ __fontScale__ | the font for labels |
| __orientation__ | *read-only* the orientation of this axis after it has been add as a X/Y axis |
| __position__ | the position in a plot, can be `NEGATIVE_SIDE` or `POSITIVE_SIDE` |
| __axisLineWidth__ | the axis line width is pt(1/72 inch) |
| __gridLines__ | show/hide grey lines in corresponding of major ticks of the axis |
| __minorGridLines__ | show/hide grey lines in corresponding of major ticks of the axis |
| __tickVisible__ | the tick mark is shown or not |
| __tickSide__ | the side of the ticks, can be `INWARD`, `OUTWARD` or `BOTH` |
| __tickHeight__ | the height of the major ticks |
| __minorTickHeight__ | the height of the minor ticks |
| __tickLineWidth__ | the line width for ticks and minor ticks |
| __labelVisible__ | show/hide labels |
| __labelSide__ | the size of the labels, can be `INWARD`, `OUTWARD` |
| __labelOrientation__ | the orientation of the labels, can be `HORIZONTAL`, `VERTICAL` |
| __labelColor__ | the color of the labels |

### Properties of an axis title

| property | description |
|----------|-------------|
| __visible__  | show/hide the axis title |
| __color__ | the color of the title text |
| __fontName__  | the font name of the title text |
| __fontStyle__ | the font style of the title text |
| __fontSize__ | the font size of the title text |
| __fontScale__ | the scale apply to the font size of axis when font size of title is `NaN`. the default scale is `1.5` |
| __text__| the title text |


## Managing Axis Ticks

Every axis has an axis tick manager. It manages tick values and labels.

By default, the axis tick values is automatically calculated by axis range, tick number and axis type of its AxisTransform.

### properties

| property | description |
|----------|-------------|
__tickTransform__ | defines the relationship between data point value and tick value. The default value is <code>null</code>, means there is no transformation between user value and tick value.
__range__ | the tick range
__autoTickValues__ | Set to `true` to indicate the tick values need to be auto calculated from __tickInterval__, or `false` to use user assigned values by setFixedTickValues(Object).
__fixedTickValues__ | an array of numbers to representing the fixed tick positions.
__fixedMinorTickValues__ | an array of numbers to represent the fixed minor tick positions
__autoTickInterval__ | Set to `true` to indicate the tick interval need to be auto calculated from __tickNumber__, or `false` to disable auto-calculation and keep using the current interval.
__tickInterval__ | the interval between two major ticks.
__tickOffset__ | the offset from the default tick values. The default offset is `0`.
__tickNumber__ | the proposed number of ticks in the axis. The actual number may be different from the given number. The default value is `11`.
__autoReduceTickNumber__ | controlls if the tick number is allowed to be automatically reduced to avoid tick labels overlap. It's enabled by default.
__autoMinorTickNumber__ | controlls if the minor ticks number is derived from tick interval. It's enabled by default.
__minorTickNumber__ | the number of minor ticks displayed between two major ticks. The default value is `0`.
__labelInterval__ | The tick labels are displayed after that number of ticks. The default value is `1`.
__autoLabelFormat__ | controlls if labels format is auto calculated or keep using the current format. It's enabled by default.
__labelTextFormat__ | the java.text.Format object that is used to format the tick labels. Can be `null`, means the __labelFormat__ will be used.
__labelFormat__ | the printf-style format to format the tick labels.
__fixedLabelString__ | an array of String to substitute the labels of the fixed ticks. 






## Managing Axis Transform

Every axis tick manager has an axis transform, which defines the transformation between world space and paper space along the X/Y direction.

By default, a new created axis tick manager has its own axis transform. An axis tick manager can join another axis transform. This is useful when a main axis and an auxiliary axis have same range, and different tick transform.

### join an axis transform

Java

```java
axis2.getTickManager().setAxisTransform((axis1.getTickManager().getAxisTransform());
```

Jython

```python
axis2.tickManager.axisTransform = axis1.tickManager.axisTransform
```

### properties

| property | description |  
|----------|-------------|
__type__ | the the type of an axis transform. It defines defaultTransformType, tick algorithms for `LINEAR`/`LOGARITHMIC` TransformType, etc. There are several pre-defined type, `NUMBER`, `DATE`, `DATE_UTC_US`, `TAI_MICROS_UTC_US`, `RIGHT_ASCENSION`, `DECLINATION`. The default type is `NUMBER`.
__transform__ | the transform type, can be `LINEAR` or `LOGARITHMIC`.
__inverted__ | controls the axis is normal or inverted.
__autoMargin__ | controls if 2 margins are  appended automatically to extend the range to a pair of axis major ticks. it's enabled by default. The minimal margin is controlled by __marginFactor__.
__marginFactor__ | the factor that the 2 margins will be appended to range on the both ends.
__coreRange__ | the core range will expand according to the settings of autoMargin and marginFactor.
__range__ | the actual range. Setting a range directly will set __coreRange__ to `null`.


## Managing axis range lock group

Every axis transfrom has an axis range lock group. By default, a new created AxisTransform  has its own range lock group. Also an AxisTransform can join a group of another AxisTransform. When one AxisTransform changes its range, all AxisTransform in the same group will follow the change together.

### join an axis range lock group

Java

```java
axis2.getTickManager().getAxisTransform().setLockGroup(axis1.getTickManager().getAxisTransform().getLockGroup());
```

Jython

```python
axis2.tickManager.axisTransform.lockGroup = axis1.tickManager.axisTransform.lockGroup
```

### properties

| property | description |  
|----------|-------------|
__autoRange__ | the range of the axis group is calculate automatically to display all valid values of all Layers. It's enabled by default.
__zoomable__ | controls if this AxisRangeLockGroup can be zoomed by Plot.zoomXRange(double, double)} or Plot.zoomYRange(double, double)}. The 2 methods are used to marquee zoom a plot by mouse. It's enabled by default.
