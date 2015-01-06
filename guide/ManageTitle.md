Managing titles
===============

## Adding titles to a plot

Titles can be added to a plot. Every title can have its own font scale, color and position.

Java
```java
import org.jplot2d.element.*

ElementFactory ef = ElementFactory.getInstance();
Plot plot = ef.createPlot();

Title title = ef.createTitle("Custom Title");
title.setFontScale(2);
plot.addTitle(title);
Title subtitle = ef.createTitle("Custom Subtitle");
subtitle.setFontScale(1.2f);
plot.addTitle(subtitle);
Title copyRight = ef.createTitle("\u00A9 2012 jplot2d project (LGPL)");
copyRight.setFontScale(1);
copyRight.setColor(Color.BLUE.darker());
copyRight.setPosition(Title.Position.BOTTOMRIGHT);
plot.addTitle(copyRight);
```

Jython
```python
from org.jplot2d.python import *

p = plot()
p.addTitle(title("Custom Title", fontScale=2))
p.addTitle(title("Custom Subtitle", fontScale=1.2))
p.addTitle(title(u"\u00A9 2012 jplot2d project (LGPL)", fontScale=1, color=BLUE.darker(), position=Title.Position.BOTTOMRIGHT))
```

## Retrieving titles from a plot

All titles can be retrieved from a plot.

Java
```java
Title[] titles = plot.getTitles();
```

Jython
```python
titles = plot.titles
```

A single title can be retrieved from a plot by its index.

Java
```java
Title title = plot.getTitle(index);
```

Jython
```python
title = plot.getTitle(index)
```

## Setting a title visible/invisible

A title can be set invisible or visible.

Java
```java
// invisble
title.setVisible(false);
// visible
title.setVisible(true);
```

Jython
```python
# invisible
title.visible = 0
# visible
title.visible = 1
```

## Removing a title

A title can be removed from a plot.

Java
```java
plot.removeTitle(title)
```

Jython
```python
plot.removeTitle(title)
```
