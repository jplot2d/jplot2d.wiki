Managing XY Graphs
==================

## Creating a XY graph

A XY graph can be created with a XYGraphData and an optional name. The name will displayed in plot legend.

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

A XY graph can be created with a ArrayPair object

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

A XY graph can be created with a ArrayPair object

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

A XY graph can be created with 2 double arrays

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

A XY graph can be created with 6 double arrays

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



