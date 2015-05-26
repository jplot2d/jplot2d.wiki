Managing XY Graphs
==================

## Creating an XY graph

An XY graph can be created with an XYGraphData and an optional name. The name will displayed in plot legend.

Java

```java
ElementFactory ef = ElementFactory.getInstance();

double[] x = new double[] {0,1,2,3};
double[] y = new double[] {0,2,1,4};
XYGraph graph = ef.createXYGraph(new XYGraphData(new ArrayPair(x, y)), "Graph A")
```

Jython

```python
x = 0,1,2,3
y = 0,2,1,4
graph = xygraph(XYGraphData(ArrayPair(x,y)), "Graph A")
```

### with an ArrayPair object for data points

An XY graph can be created with a ArrayPair object

Java

```java
ElementFactory ef = ElementFactory.getInstance();

double[] x = new double[] {0,1,2,3};
double[] y = new double[] {0,2,1,4};
XYGraph graph = ef.createXYGraph(new ArrayPair(x, y), "Graph A")
```

Jython

```python
x = 0,1,2,3
y = 0,2,1,4
graph = xygraph(ArrayPair(x,y), "Graph A")
```

### with 3 ArrayPair objects for data points, x erros and y errors

An XY graph can be created with a ArrayPair object

Java

```java
ElementFactory ef = ElementFactory.getInstance();

double[] x = new double[] {0,1,2,3};
double[] xErrorLow = new double[] {0.1,0.1,0.2,0.3};
double[] xErrorHigh = new double[] {0.2,0.2,0.1,0.1};
double[] y = new double[] {0,2,1,4};
double[] yErrorLow = new double[] {0.1,0.1,0.2,0.3};
double[] yErrorHigh = new double[] {0.2,0.2,0.1,0.1};
XYGraph graph = ef.createXYGraph(new ArrayPair(x, y),
    new ArrayPair(xErrorLow, xErrorHigh),
    new ArrayPair(yErrorLow, yErrorHigh), "Graph A")
```

Jython

```python
x = 0,1,2,3
xErrorLow = 0.1,0.1,0.2,0.3;
xErrorHigh = 0.2,0.2,0.1,0.1;
y = 0,2,1,4
yErrorLow = 0.1,0.1,0.2,0.3;
yErrorHigh = 0.2,0.2,0.1,0.1;
graph = xygraph(ArrayPair(x,y),ArrayPair(xErrorLow,xErrorHigh),ArrayPair(yErrorLow,yErrorHigh),"Graph A")
```

### with 2 double arrays for data points

An XY graph can be created with 2 double arrays

Java

```java
ElementFactory ef = ElementFactory.getInstance();

double[] x = new double[] {0,1,2,3};
double[] y = new double[] {0,2,1,4};
XYGraph graph = ef.createXYGraph(x, y, "Graph A")
```

Jython

```python
x = 0,1,2,3
y = 0,2,1,4
graph = xygraph(x, y, "Graph A")
```

### with 6 double arrays for data points, x errors, y errors

An XY graph can be created with 6 double arrays

Java

```java
ElementFactory ef = ElementFactory.getInstance();

double[] x = new double[] {0,1,2,3};
double[] xErrorLow = new double[] {0.1,0.1,0.2,0.3};
double[] xErrorHigh = new double[] {0.2,0.2,0.1,0.1};
double[] y = new double[] {0,2,1,4};
double[] yErrorLow = new double[] {0.1,0.1,0.2,0.3};
double[] yErrorHigh = new double[] {0.2,0.2,0.1,0.1};
XYGraph graph = ef.createXYGraph(x, y, xErrorLow, xErrorHigh, yErrorLow, yErrorHigh, "Graph A")
```

Jython

```python
x = 0,1,2,3
xErrorLow = 0.1,0.1,0.2,0.3;
xErrorHigh = 0.2,0.2,0.1,0.1;
y = 0,2,1,4
yErrorLow = 0.1,0.1,0.2,0.3;
yErrorHigh = 0.2,0.2,0.1,0.1;
graph = xygraph(x,y,xErrorLow,xErrorHigh,yErrorLow,yErrorHigh,"Graph A")
```


## Stylize an XY graph

The are many properties to define the style of an XY graph.

### Line

| property | description |  
|----------|-------------|
__chartType__ | the chart type, can be `LINECHART`, `HISTOGRAM`, `HISTOGRAM_EDGE`
__lineVisible__ | show/hide the chart line
__lineStroke__ | the Stroke to be used to draw the chart line. The default line width is 0.5 pt.

### Symbols

The symbols can be drawn on the location of data points.

| property | description |  
|----------|-------------|
__symbolVisible__ | show/hide the symbols drawn on the location of data points
__symbolShape__ | the shape to be used to draw symbols
__symbolSize__ | the size of symbols in pt (1/72 inch). The default size is 8.0 pt.
__symbolColor__ | the overall color of the symbols, default to the line color.

It's possiible to assign colors for individual symbols

| method | description |  
|--------|-------------|
__getIndSymbolColor(int idx)__ | get the special color for given data point index
__setIndSymbolColor(int idx, Color color)__ | sets special color to the data point index
__setIndSymbolColor(int[] idxes, Color color)__ | Sets special color to data point indexes
__clearIndSymbolColor()__ | clear individual symbol colors and reset all data point to the overall symbol color

### Error Bar

| property | description |  
|----------|-------------|
__errorBarCapSize__ | the errorbar cap size in pt. The default cap size is 0, means no cap is drawn.

### Filling

The closed line or the area between the line and an axis can be filled with a Paint/Color.

| property | description |  
|----------|-------------|
__fillEnabled__ | to controll if the filling is enabled
__fillPaint__ | the paint to be used to fill the area. The default paint is RGBA(192,192,192,128)
__fillClosureType__ | the method type to close the line for filling, can be `SELF`, `LEFT`, `RIGHT`, `TOP`, `BOTTOM`. The default value is `SELF`