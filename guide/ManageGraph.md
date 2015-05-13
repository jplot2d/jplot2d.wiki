Managing graphs
===============

There is 3 kind of graphs

  * __XYGraph__, to display X/Y chart.
  * __ImageGraph__, to display a pseudo-color image. Its data is a single band intensity values.
  * __RGBImageGraph__, to display a 3-bands data and map them to RGB colors.

Every kind of graph has its special properties, see

  * [[Managing XY Graphs | ManageXYGraph]]
  * [[Managing Image Graphs | ManageImageGraph]]
  * [[Managing RGB Image Graphs | ManageRGBImageGraph]]

## Creating a graph

A 2d graph can be created with 2 double array

Java

```java
ElementFactory ef = ElementFactory.getInstance();

double[] x = new double[] {0,1,2,3};
double[] y = new double[] {0,2,1,4};
XYGraph graph = ef.createXYGraph(x, y)
```

Jython

```python
x = 0,1,2,3
y = 0,2,1,4
graph = xygraph(x, y)
```

## Adding a graph to a layer

Java

```java
layer.addGraph(graph)
```

Jython

```python
layer.addGraph(graph)
```

## Retrieving graphs from a layer

All graphs can be retrieved from a layer.

Java

```java
Graph[] graphs = layer.getGraphs();
```

Jython

```python
graphs = layer.graphs
```

A single graph can be retrieved from a layer by its index.

Java

```java
Graph graph = layer.getGraph(index);
``` 

Jython

```python
graph = layer.getGraph(index)
```

## Setting a graph visible/invisible

A graph can be set invisible or visible.

Java

```java
// invisble
graph.setVisible(false);
// visible
graph.setVisible(true);
```

Jython

```python
# invisible
graph.visible = 0
# visible
graph.visible = 1
```

## Removing a graph

A graph can be removed from a layer.

Java

```java
layer.removeGraph(graph)
```

Jython

```python
layer.removeGraph(graph)
```
