Exporting a plot to a PNG, PDF or EPS file
==========================================

A plot can export to a PNG, PDF or EPS file.

Note: the ext libs contains jars for exporting to PDF and EPS files

 * For exporting to PDF file, the itext-2.1.7.jar should be included in classpath
 * For exporting to EPS file, the xmlgraphics-commons-1.4.jar should be included in classpath


Java

```java
import org.jplot2d.env.RenderEnvironment;
import org.jplot2d.renderer.EpsExporter;
import org.jplot2d.renderer.PdfExporter;
import org.jplot2d.renderer.PngFileExporter;

RenderEnvironment env = new RenderEnvironment(1);
env.setPlot(plot);
env.exportToPng("/tmp/demo.png"));
env.exportToPdf("/tmp/demo.pdf"));
env.exportToEps("/tmp/demo.eps"));
```

Jython

```python
from org.jplot2d.python import *
from org.jplot2d.env import RenderEnvironment

env = RenderEnvironment(true);
env.setPlot(plot);
env.exportToPng("/tmp/demo.png"));
env.exportToPdf("/tmp/demo.pdf"));
env.exportToEps("/tmp/demo.eps"));
```