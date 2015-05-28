Managing Legends
================

Every plot has a legend to display legend items. If there is no visible item in a legend, it will not show.

## Get legend of a plot

Java

```java
Legend legend = p.getLegend()
```

Jython

```python
legend = p.legend
```

## Legend Properties

| property | description |  
|----------|-------------|
| __fontName__ __fontStyle__<br/>__fontSize__ __fontScale__ | the default font for all items |
| __visible__  | show/hide the legend |
__enabled__ | control if the legend can display items. If disabled, the items will be displayed in parent legend. It's enabled by default.
__position__ | the position in its plot. the position can be `FREE`, `TOPLEFT`, `TOPCENTER`, `TOPRIGHT`, `BOTTOMLEFT`, `BOTTOMCENTER`, `BOTTOMRIGHT`, `LEFTTOP`, `LEFTMIDDLE`, `LEFTBOTTOM`, `RIGHTTOP`, `RIGHTMIDDLE`, `RIGHTBOTTOM`. The default position is `BOTTOMCENTER`.
__location__ | the location in the paper space of its plot. When the position is not `FREE`, the location is calculated by the layout director of its plot. Setting a new location will change legend position to `FREE`.
__HAlign__ | the horizontal alignment. The alignment can be `LEFT`, `CENTER`, or `RIGHT`. When the position is not `FREE`, the align is calculated by the layout director of its plot.
__VAlign__ | the vertical alignment. The alignment can be `TOP`, `MIDDLE`, or `BOTTOM`. When the position is not `FREE`, the align is calculated by the layout director of its plot.
__columns__ | the number of columns to arrange the legend items. When the position is not `FREE`, the columns is calculated by the layout director of its plot.
__rowSpacingFactor__ |  the row spacing factor. The row spacing is factor * row height. The default factor is `0.125`.
__borderVisible__ | show/hide the legend border. By default, the legend border is visible.
__movable__ | controll if the component is movable by mouse dragging. By default, a legend is movable.

## Legend items

An item in a legend to show a short line and a text. It will be hosted by the legend of the plot which host the Graph. If the hosting legend is disabled, it will be hosted by the legend of parent plot.

Every XYGraph has a legend item. The text in a legend item is the name of the XYGraph. If the name of XYGraph is `null`, the legend item will not show.

| property | description |  
|----------|-------------|
| __fontName__ __fontStyle__<br/>__fontSize__ __fontScale__ | the font for the text |
__visible__ | show/hide a legend item
__symbolSize__ | the size of the symbol draw in legend item. The default symbol size is `NaN`, means the same size as the symbol size of XYGraph.

