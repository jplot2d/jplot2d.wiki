Managing subplots
=================

## Creating a subplot

A subplot is same as a plot, except its size are managed by the layout director of its parent plot. By the creating method, the subplot is different from a plot

  * the subplot has no extra margin
  * the font size and color are unassigned, means inherit from its parent plot
  * the container size and size mode are unassigned

Java

```java
import org.jplot2d.element.*

ElementFactory ef = ElementFactory.getInstance();
Plot plot = ef.createSubplot();
```

Jython

```python
from org.jplot2d.python import *

p = subplot()
```


## Adding a subplot to a plot

Before adding a subplot, a layout dicrector must be assigned to the plot. There is 2 layout dicrectors can deal with subplots

  * GridLayoutDirector
  * OverlayLayoutDirector

### GridLayoutDirector

Subplots are placed side-bye-side. Usually the parents plot has no axis and graph. The plot space is distributed to subplots according to ratio of their preferedContentSize. The preferred content size of plot is calculated by subplots' prefered content size.

The constrant of subplots is GridConstraint, to define the x,y indexes in the grid of grid layout.

Java

```java
plot.setLayoutDirector(new GridLayoutDirector());
plot.addSubplot(subplot0, new GridConstraint(0,0))
plot.addSubplot(subplot1, new GridConstraint(0,1))
```

Jython

```python
plot.setLayoutDirector(GridLayoutDirector());
plot.addSubplot(subplot0, GridConstraint(0,0))
plot.addSubplot(subplot1, GridConstraint(0,1))
```

### OverlayLayoutDirector

All subplots are placed over the top of each other, inside the parent plot's content area. The preferred content size of the parent plot is calculated by the its contents, not consider the subplots.

The constraint of subplot is BoundsConstraint, to define the gaps between the content bounds of subplot and its parent plot's content bounds. The gaps can be fixed gaps + elastic gaps.

Java

```java
plot.setLayoutDirector(new OverlayLayoutDirector());
plot.addSubplot(subplot0, new BoundsConstraint(0.05, 0.05, 0.45, 0.45))
```

Jython

```python
plot.setLayoutDirector(OverlayLayoutDirector());
plot.addSubplot(subplot0, BoundsConstraint(0.05, 0.05, 0.45, 0.45))
```

## Retrieving subplots from a plot

All subplots can be retrieved from a plot.

Java

```java
Plot[] subplots = plot.getSubplots();
```

Jython

```python
subplots = plot.getSubplots();
```

A single subplot can be retrieved from a plot by its index.

Java

```java
Plot subplot = plot.getSubplot(index);
``` 

Jython

```python
subplot = plot.getSubplot(index);
```

## Setting a subplot visible/invisible

A subplot can be set invisible or visible.

Java

```java
// invisble
subplot.setVisible(false);
// visible
subplot.setVisible(true);
```

Jython

```python
# invisible
subplot.visible = 0
# visible
subplot.visible = 1
```

## Removing a subplot

A subplot can be removed from a plot.

Java

```java
plot.removeSubplot(subplot)
```

Jython

```python
plot.removeSubplot(subplot)
```
