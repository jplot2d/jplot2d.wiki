Mouse Interaction
=================

User can use mouse to manipulate a plot. The behaviors are pre-define when display a plot in a JPlot2DComponent or JPlot2DComposite.

## Selecting

A plot compoment can be selected my moving mouse into its boundary. When a component is selected, a border is drawn around it.

## Moving

Some plot compoment are movable. User can drag a component to a new location.

## Zooming and Panning

### In plot content area

| behavior | description |  
|----------|-------------|
adaptive zooming | ctrl-click (meta-click on Mac OS), to set proper range for all axes in the plot to show all valid data points.
marquee zooming | drag with mouse button 1, to select a area and zoom into it.
wheel zooming | rotate the mouse wheel, to zoom in/out the plot.
wheel finer zooming | ctrl-rotate the mouse wheel, to zoom in/out the plot finer.
panning | drag with mouse middle button, to pan the plot.

### In a selected axis (by moving mouse in an axis area)

| behavior | description |  
|----------|-------------|
adaptive zooming | ctrl-click (meta-click on Mac OS), to set proper range for the axes to show all valid data points.
marquee zooming | drag with mouse button 1, to select a area and zoom into it  on the axis direction.
wheel zooming | rotate the mouse wheel, to zoom in/out the plot  on the axis direction.
wheel finer zooming | ctrl-rotate the mouse wheel, to zoom in/out the plot finer on the axis direction.
panning | drag with mouse middle button, to pan the plot on the axis direction.

## Coordinates Tooltip

Press down the shift key, a crosshair will appear to show the coordinates.
Moving mouse while holding the shift key, the coordinates will update continuously.

## Adjust Gain/Bias

Move mouse pointer into a colorbar, 2 sliders will show on the axes of the colorbar. The upper/left slider is for gain, the right/bottom slider is for bias. The slider value is shown in a tooltip while dragging.