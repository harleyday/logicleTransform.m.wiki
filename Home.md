Welcome to the Logicle_transform wiki!
#Origins
The MATLAB implementation of the logicle transform is based on C code by Wayne A. Moore and
David R. Parks, which was released under the Revised Berkeley Software Distribution open source license for free use in cytometry software. The C implementation may be found in the supporting information of "Update for the logicle data scale including operational code implementations" (DOI: 10.1002/cyto.a.22030).


I have developed this implementation in order to avoid the complication of using MATLAB MEX files to use the C implementation already available.


This implementation may seem a little clunky as it was designed for C, not MATLAB. For certain parameter values, the transformation also produces small discontinuities, which should be remedied.

#Future work
* Debug to eradicate discontinuities from the transformation. Values of T = 10000, W = 1, M = 3.5272, A = 0.4 offer reasonable transformation of datasets I work with. However, setting M=5 yields discontinuities.
* Update the search algorithms within this code, making use of MATLAB's built-in algorithms for simplicity. The binary search algorithm is not very well written here.
* Implement axes labelling. I have not yet "translated" this C code from the article described above. Currently, data is displayed on axes with limits [0 1].