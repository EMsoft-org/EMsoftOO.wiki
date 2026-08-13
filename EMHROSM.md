# Program: EMHROSM
Dictionary indexing (DI) produces, among other things, a so-called ***Orientation Similarity Map***, i.e., a map for which the intensity in each pixel measures how many of the top N matches that pixel has in common with its nearest neighbors.  For a well annealed material, neighbouring pixels have very similar top match lists, so the OSM value will be high; near grain boundaries, one or more of the neighbors will have a completely different top match list, so the OSM value will be substantially smaller.  As a result, Orientation Similarity maps (OSMs) generally show a clear outline of the microstructural components (grains, phases, voids, etc.). 

In large grained materials that are partially deformed or partially recrystallized, the OSM can reveal the presence of dislocation walls and substructures inside the grains.  Generally, due to the way the orientation sampling is carried out in a normal dictionary indexing run, there is a relatively large step size (1.4° is the default) in orientation space.  The conventional OSM is computed using the top N best matches but the corresponding orientations are all relatively far apart.  The normal next step is to carry out an orientation refinement using the **EMFitOrientation** program, which generally improves orientations down to an accuracy of 0.1° or so, depending on the quality of the data set. The refinement step, however, can not produce a higher resolution OSM since there is no longer a list of top best matches.  The present program **EMHROSM** provides a way to improve the angular resolution (HR = high angular resolution) of the OSM by generating orientation samples that have a much smaller step size and are sampled from a misorientation ball around the refined grain orientation.

The **EMHROSM** program requires the original experimental EBSD pattern file, a master pattern file, and a dot product file that contains refined orientations (the first two files are part of the EMDI namelist file and need not be specified separately).  The **EMHROSM** program provides a tool to create a new OSM file by indexing a per-grain dictionary for a small orientation ball surrounding the refined grain orientation (for the case of a polycrystalline data set); alternatively, for a single crystal sample or a large-grained sample (with only a handful of grains in the ROI), the number of per-grain indexing runs will be small, but there may be many patterns for each grain.  

As always, the program uses a template file generated as follows:

```fortran
EMHROSM -t
```
and its content is as follows:

```fortran
 &HROSMdata
! The line above must not be changed
!
! The values below are the default values for this program
!
! [deg] max grain misorientation angle for clustering
 gangle = 5.0,
! [deg] misorientation ball radius for sampling
 misorang = 5.0,
! number of sampling points along radius of misorientation ball
 nsamples = 20,
! number of top matches to use for the OSM (overrides the value in the EMDI namelist)
 nsom = 10,
! the grain clustering algorithm leaves an empty border around every grain; use 
! the dilate parameter to apply a dilation operator to each grain to close that border
 dilate = .FALSE.,
! method to use for grain orientation averaging
! - 'center' of grain (default)
! - 'averageVMF' use von Mises-Fisher averaging
! - 'averageWAT' use Watson averaging
 orav = 'center',
! for von Mises-Fisher and Watson, we need the number of EM runs and the 
! number of iterations per run; below are the default values. They will likely
! need to be increased, not decreased
 numEM = 25,
 numIter = 40,
! input dot product file
 dpfile = 'undefined',
! output HDF5 file (contains grain clustering result, refined orientations, and new OSM)
 OSMfile = 'undefined',   
! new high resolution Orientation Similarity Map
 OSMtiff = 'undefined',   
! optional prefix for IPF map output
 IPFmap = 'undefined',
! Set the memory threshold [in Gb] beyond which a temporary file of pre-processed patterns will be used
! For grains with a total pre-processed set of patterns that occupy less memory than the number
! set by this parameter, the entire computation will be carried out in RAM (no temporary files).
 maxRAMmem = 1.0,
 /
```
The grains are determined by a simple clustering algorithm based on the KAM map; this routine needs a threshhold angle, *gangle*, to determine when the orientation change indicates a grain boundary.  The parameter *misorang* specifies the radius of the misorientation ball used to determine each grain's dictionary; *nsamples* is the number of samples along the radius of the ball in the direction parallel to the cubochoric *x* axis. Details about misorientation ball sampling can be found in [this paper](https://doi.org/10.1088/0965-0393/24/8/085013). The *dilate* parameter can be used to apply a dilation operator to the segmented grains to close the often wide empty space along the grain boundaries. There are three ways to compute the orientation of each grain (i.e., the orientation to be used as the center of each misorientation ball): *center* uses the orientation corresponding to the central pixel in the grain bounding box; *averageVMF* uses von Mises-Fisher distribution to obtain the mean quaternion; and *averageWAT* does the same using the Watson distribution on the unit quaternion sphere.  Note that the latter two are signficantly slower than the first option, but generally more accurate.  The *numEM* and *numIter* parameters set the number of expectation maximization steps to be used, as well as the number of iterations within each EM step (see [this paper](https://ieeexplore.ieee.org/document/7266631)) for more detailed information. The other parameters are strings to locate the dot product file, an HDF5 output file with all the program results, a merged OSM map file, and three IPF maps for the new orientations.  As usual, the filenames are relative to *EMdatapathname*.

## Example
As an example of a nice application of this program, we consider a 70% cold-rolled high-purity Al sample that was partially recrystallized. A 728x689 pattern EBSD data set with a pattern size of 480x480 was acquired at 10 kV with a small step size of 200 nm.  For the orientation sampling, the orientations near the center of each grain were extracted from the list of refined orientations, and for each a misorientation ball of radius 10° was used, with 25 sampling steps along the radius of the ball, leading to 132,651 sampled orientations with a sampling step size of around 0.4°.  Given the size of the ROI, the data set was subdivided into nine smaller ROIs of 242x229 patterns each, and the OSMs from those regions were then merged into a single high angular resolution OSM that clearly shows an intricate network of dislocation walls in each of the grains.

The field of view is 145 micron wide.  On the left, the result from a standard EMDI run is shown; some weak contrast is visible inside each of the grains.  On the right, the result of an EMHROSM run is shown (both images are montages of 3x3 OSM maps); the dislocation walls inside each grain are clearly visible with strong contrast.

![(left) OSM after standard DI run; (right) result from HROSM run](images/Al-HROSM.jpeg)\
