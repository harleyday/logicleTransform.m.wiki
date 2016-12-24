#Alternative implementations
---
##C/C++ and Java
---
There is already in existence C/C++ and Java code by Wayne A. Moore and
David R. Parks, which was released under the Revised Berkeley Software Distribution open source license for free use in cytometry software. The C/C++ and Java implementations may be found in the supporting information of "Update for the logicle data scale including operational code implementations" [doi:  10.1002/cyto.a.22030](http://onlinelibrary.wiley.com/doi/10.1002/cyto.a.22030/abstract).

##R
---
The R implementation of the logicle transform may be found in the flowCore package for R, distributed by Bioconductor. This package actually uses the C++ implementation mentioned above.

To install this package, start R and enter:
```R
## try http:// if https:// URLs are not supported
source("https://bioconductor.org/biocLite.R")
biocLite("flowCore")
```

##FlowJo
---
A commonly-used tool for flow cytometry data analysis and presentation is FlowJo, which also provides logicle transform display for scatter data. However, this options is not free.