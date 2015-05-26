Managing RGB Image Graphs
=====================

An RGB image graph can display 3-bands data and map them to RGB color.

## Creating an Image graph

An image graph can be created with an MultiBandImageData.

Java

```java
ElementFactory ef = ElementFactory.getInstance();

float[][] r2d = new float[][] { { 0, 1 }, { 2, 3 } };
float[][] g2d = new float[][] { { 3, 0 }, { 1, 2 } };
float[][] b2d = new float[][] { { 2, 3 }, { 0, 1 } };

ImageDataBuffer redBuffer = new FloatDataBuffer.Array2D(r2d);
ImageDataBuffer greenBuffer = new FloatDataBuffer.Array2D(g2d);
ImageDataBuffer blueBuffer = new FloatDataBuffer.Array2D(b2d);

RGBImageGraph graph = createRGBImageGraph(new MultiBandImageData(new ImageDataBuffer[]{redBuffer, greenBuffer, blueBuffer}, 2, 2))
```

Jython

```python
r2d = [[0,1],[2,3]]
g2d = [[3,0],[1,2]]
b2d = [[2,3],[0,1]]

redBuffer = FloatDataBuffer.Array2D(r2d);
greenBuffer = FloatDataBuffer.Array2D(gr2d);
blueBuffer = FloatDataBuffer.Array2D(b2d);

graph = rgbimagegraph(MultiBandImageData([redBuffer, greenBuffer, blueBuffer], 4, 3))
```

### with an ImageDataBuffer array, with, height and an optional ImageCoordinateReference

An image graph can be created with an ImageDataBuffer object

Java

```java
ElementFactory ef = ElementFactory.getInstance();

float[][] r2d = new float[][] { { 0, 1 }, { 2, 3 } };
float[][] g2d = new float[][] { { 3, 0 }, { 1, 2 } };
float[][] b2d = new float[][] { { 2, 3 }, { 0, 1 } };

ImageDataBuffer redBuffer = new FloatDataBuffer.Array2D(r2d);
ImageDataBuffer greenBuffer = new FloatDataBuffer.Array2D(g2d);
ImageDataBuffer blueBuffer = new FloatDataBuffer.Array2D(b2d);

RGBImageGraph graph = createRGBImageGraph(new ImageDataBuffer[]{redBuffer, greenBuffer, blueBuffer}, 2, 2)
```

Jython

```python
r2d = [[0,1],[2,3]]
g2d = [[3,0],[1,2]]
b2d = [[2,3],[0,1]]

redBuffer = FloatDataBuffer.Array2D(r2d);
greenBuffer = FloatDataBuffer.Array2D(gr2d);
blueBuffer = FloatDataBuffer.Array2D(b2d);

graph = rgbimagegraph([redBuffer, greenBuffer, blueBuffer], 4, 3)
```

### with 3 2d-arrays

An XY graph can be created with 2 double arrays

Java

```java
ElementFactory ef = ElementFactory.getInstance();

ElementFactory ef = ElementFactory.getInstance();

float[][] r2d = new float[][] { { 0, 1 }, { 2, 3 } };
float[][] g2d = new float[][] { { 3, 0 }, { 1, 2 } };
float[][] b2d = new float[][] { { 2, 3 }, { 0, 1 } };

RGBImageGraph graph = createRGBImageGraph(r2d, g2d, b2d)
```

Jython

```python
r2d = [[0,1],[2,3]]
g2d = [[3,0],[1,2]]
b2d = [[2,3],[0,1]]

graph = rgbimagegraph(r2d, g2d, b2d)
```


## Processing a RGB image graph

A RGBImageMapping is created when creating an RGB image graph. It defines how to transform the data of 3 bands to a final displayable image. The transformation take these steps:

  * Apply band transform on R,G,B bands
    * Apply limit algorithm
    * Apply intensity transform
    * Apply bias/gain. method of Schlick [(C. Schlick, Fast Alternatives to Perlin's Bias and Gain Functions)](http://dept-info.labri.fr/~schlick/DOC/gem2.ps.gz)
  * Zoom to the correct size for display

### RGBImageMapping

| property | description |  
|----------|-------------|
__redTransform__ | the ImageBandTransform of R band
__greenTransform__ | the ImageBandTransform of G band
__blueTransform__ | the ImageBandTransform of B band

### ImageBandTransform
  
| property | description |  
|----------|-------------|
__limitsAlgorithm__ | the algorithm to calculate cutting limits. The default algorithm is `MinMaxAlgorithm`  
__intensityTransform__ | a user provided interface to apply an intensity inttrasform.
__bias__ | the bias value. The default value is `0.5`.
__gain__ | the gain value. The default value is `0.5`.


### LimitsAlgorithm

There are 3 avialable limits algorithm

  * __FixedLimitsAlgorithm__, to set the lower and upper limits to the user given limit values.
  * __MinMaxAlgorithm__, to set the upper and lower limits to the min and max values.
  * __PercentAlgorithm__, to set the upper and lower limits to based on the specified percentage. A histogram of the data is created and the limits are set to display the percentage, about the mean value.

