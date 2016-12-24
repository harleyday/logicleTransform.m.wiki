Welcome to the Logicle_transform wiki!

#Origins
The MATLAB implementation of the logicle transform is based on C and java code by Wayne A. Moore and
David R. Parks, which was released under the Revised Berkeley Software Distribution open source license for free use in cytometry software. The C, java and R implementations may be found in the supporting information of "Update for the logicle data scale including operational code implementations" [doi:  10.1002/cyto.a.22030](http://onlinelibrary.wiley.com/doi/10.1002/cyto.a.22030/abstract). The R implementation of the logicle transform may be found in the flowCore package for R, distributed by Bioconductor. In install this package in R, use:
```R    
    ## try http:// if https:// URLs are not supported
    source("https://bioconductor.org/biocLite.R")
    biocLite("flowCore")
```

I have developed this implementation in order to avoid the complication of using MATLAB MEX files to use the C implementation already available. This implementation is easily modified and extended within MATLAB.