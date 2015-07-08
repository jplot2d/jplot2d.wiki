Managing Colorbar
=================

A Colorbar contains a image to shows the color mapping of image graphs, and 2 axes. It also contains a special __AxisTransform__, whoes range is automatically updated when image mapping changes.

[[colorbar.png]]

## Creating and Adding a colorbar to a plot

Colorbars can be added to a plot. The new created colorbar doesn't show the image. since the image mapping is not assigned yet. After a colorbar is added, an image mapping can be assigned to it.

```java
import org.jplot2d.element.*

ElementFactory ef = ElementFactory.getInstance();
Plot plot = ef.createPlot();

Axis xaxis = factory.createAxis();
Axis yaxis = factory.createAxis();
p.addXAxis(xaxis);
p.addYAxis(yaxis);

Layer layer = factory.createLayer();
plot.addLayer(layer, xaxis, yaxis);

// create a float2d array
float[][] f2d = new float[row][col];
for (int i = 0; i < row; i++) {
    for (int j = 0; j < col; j++) {
        f2d[i][j] = 1000f * (j % (i + 1)) / (i + 1);
    }
}
ImageGraph graph = ef.createImageGraph(f2d)
layer.addGraph(graph)

// create and add a colorbar
Colorbar colorbar = ef.createColorbar();
plot.addColorbar(colorbar);

// assign an image mapping
colorbar.setImageMapping(graph.getMapping());
```

Jython

```python
from org.jplot2d.python import *

p = plot()

xaxis = axis()
yaxis = axis()
p.addXAxis(xaxis)
p.addYAxis(yaxis)

layer = layer()
plot.addLayer(layer, xaxis, yaxis);

z = []
for i in range(4000):
    row = array('f')
    for j in range(8000):
        v = 1000.0 * (j % (i + 1)) / (i + 1)
        row.append(v)
    z.append(row);
graph = imagegraph(z)
layer.addGraph(graph)

# create and add a colorbar
p.addColorbar(colorbar())
# assign an image mapping
colorbar.imageMapping = graph.mapping
```

## Retrieving colorbars from a plot

All colorbar s can be retrieved from a plot.

Java

```java
Colorbar[] colorbars = plot.getColorbars();
```

Jython

```python
colorbars = plot.colorbars
```

A single colorbar can be retrieved from a plot by its index.

Java

```java
Colorbar colorbar = plot.getColorbar(index);
```

Jython

```python
colorbar = plot.getColorbar(index)
```

## Removing a colorbar

A colorbar can be removed from a plot.

Java

```java
plot.removeColorbar(colorbar)
```

Jython

```python
plot.removeColorbar(colorbar)
```

## Colorbar Properties

| property | description |  
|----------|-------------|
__fontName__ __fontStyle__<br/>__fontSize__ __fontScale__ | the default font for its axes
__visible__  | show/hide the colorbar
__position__ | the position in its plot. the position can be `TOP`, `BOTTOM`, `LEFT`, `RIGHT`. The default position is `RIGHT`.
__gap__ | the gap between the colorbar and plot content. The default value is 8 pt (1 pt = 1/72 inch).
__barWidth__ | the width of colorbar. The default value is 16 pt (1 pt = 1/72 inch).
__borderLineWidth__ | the width of border line. Setting this value will change the axis line width as well.


