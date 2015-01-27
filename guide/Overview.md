Overview
========

This guide provides several examples that show you how to create and customize plots.

This figure summarize the main features of the plot packages. Additional features not shown in this image are, for example, plotting histograms and using custom axis types (logarithmic, right ascension and declination, and so on).

[[plotdemo.png]]

## The Layout

[[plotlayout.png]]

* Content Area: The area boxed by axis lines. It hold
  * layers. Layers overlap on the content area, and hold graphs and annotation.
  * subplots
* Margin: the area arround the content area. It holds
  * Axis title and labels
  * Titles
  * Legend
* Extra Margin: the blank area arround the margin

## The Stucture

[[jplot2d-structure.png]]

### model
The model describe what the plot should be. There is many plot element for user to build models.

### Environment
The environment is a controller. It intercept commands and track changes of model, and demand renderer to generate products.

### Renderer
The renderer can produce product according to the model. There are several renderers can produce png, pdf, and images. The most important renderer is AsyncImageRenderer. It can produce BufferedImages and notify Swing or SWT component to display it.

### GUI Component
The GUI component displaies rendered images, and handel user interactions. There are 2 Components available, Swing and SWT.

## The Class Diagram of Model

[[jplot2d-uml.png]]