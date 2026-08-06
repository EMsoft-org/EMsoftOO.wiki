## Program: EMkinematical ##

This program computes a kinematical EBSD master pattern as a set of lines or bands. In the case of lines, the resulting output represents the intersections of the Kossel cones for each set of planes with the Kikuchi sphere; when bands are selected, the area between  the Kossel intersection lines is filled with a constant intensity proportional to the modulus-squared of the corresponding structure factor.  

```fortran
EMkinematical -t
```
The contents of the file are as follows:

```fortran
 &EMkinematical
! smallest d-spacing to take into account [nm]
 dmin = 0.05,
! name of crystal structure file
 xtalname = 'undefined',
! name of HDF5 output file
 datafile = 'undefined',
! microscope accelerating voltage [kV]
 voltage = 30., 
! threshold value for intensity cutoff
 thr = 1.0,
! semi edge length for output master patern (2*nx+1)
 nx = 500,
! mode  =  'lines' or 'bands'
 mode = 'lines',
 /
```
 
Example kinematical master patterns for alpha-Ti at 20 kV are shown below, lines on the left, bands on the right. For a dynamical master pattern one should use the EMMCOpenCL - EMEBSDmaster sequence of programs.
 
![Ti alpha kinematical line and band master patterns](images/kinematical.jpeg)\
