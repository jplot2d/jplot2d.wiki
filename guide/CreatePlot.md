Creating a plot
===============

## Paper size and pixel size
 * __Paper space__ Paper space is a device-independent, logical coordinate system. This space is for layout. The unit in this space is pt (1/72 inch)
 * __Device space__ Device space is a device-dependent coordinate system that varies according to the target rendering device. The unit in this space is px (pixel)
 * __scale__ Scale is the ratio of device size to paper size

## Creating a plot without a window
A plot can be create without a window. It can be exported to PNG, PDF or PS programmatically.
The default paper size is 640x480 and the default scale is 1.

Java

```java
import org.jplot2d.element.*

ElementFactory ef = ElementFactory.getInstance();
Plot plot = ef.createPlot();
```

Jython

```python
from org.jplot2d.python import *

p = plot()
```

### Change the paper size
The paper size of a plot can be changed. In the following example, the plot myPlot is resized to a width of 400 pt and a height of 300 pt:

java

```java
myPlot.setSize(400, 300);
```

Jython

```python
myPlot.setSize(400, 300);
```
The size can be assigned while creating a plot

```python
myPlot = plot(size=(400,300))
```

## Creating a plot with a frame
If you want shown a plot in a frame window, the *size mode must be set* before showing the frame. There are 3 mode can be chosen to decide the paper size and scale.

### AutoPackSizeMode
The plot paper size is auto packed to its contents. The plot content size is assigned by preferred content size. Changing the container size will change the scale, while keep the width/height ratio of plot.
The default preferred content size is 320x240.

Java

```java
Plot plot = ElementFactory.getInstance().createPlot();
plot.setPreferredContentSize(300, 300);
plot.setSizeMode(new AutoPackSizeMode());
```
Jython

```python
from org.jplot2d.python import *

p = plot(preferredContentSize=(300, 300), sizeMode=AutoPackSizeMode())
```

### FillContainerSizeMode
The scale is kept. The paper size will automatically fit the container size. The plot content size is changed as well.

Java

```java
Plot plot = ElementFactory.getInstance().createPlot();
plot.setSizeMode(new FillContainerSizeMode(1));
```
Jython

```python
from org.jplot2d.python import *

p = plot(preferredContentSize=(300, 300), sizeMode=FillContainerSizeMode(1))
```

### FixedSizeMode
The plot paper size is fixed. Changing the container size will change the scale, while keep the width/height ratio of plot.

Java

```java
Plot plot = ElementFactory.getInstance().createPlot();
plot.setSizeMode(new FixedSizeMode(480, 320));
```

Jython

```python
from org.jplot2d.python import *

p = plot(preferredContentSize=(300, 300), sizeMode=FixedSizeMode(480, 320))
```

### Display a plot in a swing frame

Java

```java
import org.jplot2d.swing.JPlot2DFrame;

JFrame frame = new JPlot2DFrame(p);
frame.setSize(480, 480);
frame.setVisible(true);
```
Jython

```python
from org.jplot2d.swing import JPlot2DFrame

pf = JPlot2DFrame(p)
pf.size = (480, 480)
pf.visible = 1
```

### Display a plot in a SWT shell

Java

```java
import org.jplot2d.swt.JPlot2DComposite;

Display display = new Display();
Shell shell = new Shell(display);
shell.setLayout(new FillLayout());

JPlot2DComposite comp = new JPlot2DComposite(shell, plot);

shell.setSize(640, 480);
shell.open();
while (!shell.isDisposed()) {
        if (!display.readAndDispatch()) {
                display.sleep();
        }
}
display.dispose();
```
