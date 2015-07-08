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

## Properties

| property | description |  
|----------|-------------|
__visible__  | show/hide the title
__color__ | the color of title text
__fontName__ __fontStyle__<br/>__fontSize__ __fontScale__ | the font for title text
__position__ | the position in a plot. the position can be `FREE`, `TOPLEFT`, `TOPCENTER`, `TOPRIGHT`, `BOTTOMLEFT`, `BOTTOMCENTER`, `BOTTOMRIGHT`. The default position is `TOPCENTER `.
__location__ | the location in the paper space of its plot. When the position is not `FREE`, the location is calculated by the layout director of its plot.
__text__ | the text to be displayed. The text can be multi-line, splited by \n. The string of every line can be in TeX-like syntax. 
__HAlign__ | the horizontal alignment. The alignment can be `LEFT`, `CENTER`, or `RIGHT`. When the position is not `FREE`, the align is calculated by the layout director of its plot.
__VAlign__ | the vertical alignment. The alignment can be `TOP`, `MIDDLE`, or `BOTTOM`. When the position is not `FREE`, the align is calculated by the layout director of its plot.
__gapFactor__ | the ratio of gap to its height. The default value is `1/4`. The gap is under the title when its position is TOPxxx, The gap is above the title when its position is BOTTOMxxx.
__movable__ | controll if the component is movable by mouse dragging. By default, a title is immovable.
