# Default namespaces HTML, XML or SVG


Jilex create some global namespaces for HTML, XML, SVG classes by default for you to use or extend.
It's native classes copies in globals objects named lowercase:
* html
* xml
* svg

> On Jilex core boot, the window object is introspected to find functions that match name "HTML<String>Element" or "SVG<String>Element".


* html.Button
* html.Ul
* html.Section
* html.Document
* xml.Document
* svg.Document
* svg.Rect
* svg.Path
