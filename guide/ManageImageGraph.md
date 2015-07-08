Managing Image Graphs
=====================

An image graph can display a pseudo-color image. Its data is a single band intensity values.

## Creating an Image graph

An image graph can be created with an SingleBandImageData.

Java

```java
ElementFactory ef = ElementFactory.getInstance();

byte[] b2d = new byte[][] {{0,1,2,3}, {1,2,3,4}, {2,3,4,5}};
ImgageGraph graph = ef.createImageGraph(new SingleBandImageData(new ByteDataBuffer.Array2D(b2d), 4, 3))
```

Jython

```python
a2d = [[0,1,2,3], [1,2,3,4], [2,3,4,5]]
graph = imagegraph(SingleBandImageData(ByteDataBuffer.Array2D(a2d), 4, 3))
```

### with an ImageDataBuffer object, with, height and an optional ImageCoordinateReference

An image graph can be created with an ImageDataBuffer object

Java

```java
ElementFactory ef = ElementFactory.getInstance();

byte[] b2d = new byte[][] {{0,1,2,3}, {1,2,3,4}, {2,3,4,5}};
ImageGraph graph = ef.createImageGraph(ByteDataBuffer.Array2D(b2d), 4, 3)
```

Jython

```python
a2d = [[0,1,2,3], [1,2,3,4], [2,3,4,5]]
graph = imagegraph(ByteDataBuffer.Array2D(a2d), 4, 3)
```

### with a 2d array of numbers

An image graph can be created with 2 double arrays

Java

```java
ElementFactory ef = ElementFactory.getInstance();

byte[] b2d = new byte[][] {{0,1,2,3}, {1,2,3,4}, {2,3,4,5}};
ImageGraph graph = ef.createImageGraph(b2d)
```

Jython

```python
a2d = [[0,1,2,3], [1,2,3,4], [2,3,4,5]]
graph = imagegraph(a2d)
```


## Processing an image graph

An ImageMapping is created when creating an image graph. It defines how to transform the data of intensity to a pseudo-color or grayscale image. The transformation take these steps:

  * Apply limit algorithm
  * Apply intensity transform
  * Apply bias/gain. method of Schlick [(C. Schlick, Fast Alternatives to Perlin's Bias and Gain Functions)](http://dept-info.labri.fr/~schlick/DOC/gem2.ps.gz)
  * Zoom to the correct size for display
  * Apply color map to produce a pseudo-color image

### ImageMapping

| property | description |  
|----------|-------------|
__limitsAlgorithm__ | the algorithm to calculate cutting limits. The default algorithm is `MinMaxAlgorithm`  
__intensityTransform__ | a user provided interface to apply an intensity inttrasform.
__bias__ | the bias value. The default value is `0.5`.
__gain__ | the gain value. The default value is `0.5`.
__colorMap__ | convert intensity rasters to displayable images. The default value is `null`, to generate grayscale images in sRGB color space.


### LimitsAlgorithm

There are 3 avialable limits algorithm

  * __FixedLimitsAlgorithm__, to set the lower and upper limits to the user given limit values.
  * __MinMaxAlgorithm__, to set the upper and lower limits to the min and max values.
  * __PercentAlgorithm__, to set the upper and lower limits to based on the specified percentage. A histogram of the data is created and the limits are set to display the percentage, about the mean value.

### ColorMap

The color map defines how to convert intensity rasters to displayable images.

| property | description |  
|----------|-------------|
__inputBits__ | the bits for the input of lookup table
__lookupTable__ | to convert intensity rasters to displayable rasters
__ColorModel__ | the color model for the lookup result.