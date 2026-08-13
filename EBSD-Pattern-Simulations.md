### Last Update: 1/10/20225

### EBSD Pattern Simulations
Once you have a complete EBSD master pattern simulation, the next step is to set up your detector parameters and grain orientations to compute actual patterns. For this help page, we will assume that you already know the relevant parameters, and you simply want to compute EBSD patterns. 

The relevant program is called **EMEBSD**, and you generate the name list file template by typing:

```fortran
EMEBSD -t
```
This progam takes many parameters; before explaining them all, a few words are in order about the internal EMsoft convention for the detector parameters. The distance L between the scintillator and the illuminated point is measured in microns. The location of the pattern center is expressed with respect to the center of the scintillator, with x-axis going to the right (when looking at the detector from the sample) and the y-axis going up; the pattern center coordinates are expressed in units of the pixel size delta. As an example, assume that the pattern center coordinates (in EMsoft units) are (pcx, pcy) = (4.5, 46.5), the sample-scintillator distance L is equal to 20,000 micron, the detector pixel size if 50 microns, and there are (Nx, Ny) = (640,480) pixels. The conversion equations to the conventional EDAX/TSL (x\*,y\*,z\*) parameters are then as follows (defining W = Nx \* delta):
- x\* = (Nx/2 + pcx)/Nx (= 0.50703);
- y\* = (Ny/2 + pcy)/Nx (= 0.44766);
- z\* = L/W (= 0.62500).

And the inverse relations are:
- pcx = Nx x\* - Nx/2
- pcy = Nx y\* - Ny/2
- L = W z\*.

Here is the list of input parameters:

```fortran
 &EBSDdata
! template file for the EMEBSD program
!
! distance between scintillator and illumination point [microns]
 L = 15000.0,
! tilt angle of the camera (positive below horizontal, [degrees])
 thetac = 10.0,
! CCD pixel size on the scintillator surface [microns]
 delta = 50.0,
! number of CCD pixels along x and y
 numsx = 0,
 numsy = 0,
! pattern center coordinates in units of pixels
 xpc = 0.0,
 ypc = 0.0,
! transfer lens barrel distortion parameter
 alphaBD = 0.0,
! energy range in the intensity summation [keV]
 energymin = 5.0,
 energymax = 20.0,
! include a realistic intensity background or not ... 
 includebackground = 'y',
! name of angle file (euler angles or quaternions); path relative to EMdatapathname
 anglefile = 'testeuler.txt',
! does this file have only orientations ('orientations') or does it also have pattern center and deformation tensor ('orpcdef')
! if anglefiletype = 'orpcdef' then each line in the euler input file should look like this: (i.e., 15 floats)
!   55.551210  58.856774  325.551210  0.0  0.0  15000.0  1.00 0.00 0.00 0.00 1.00 0.00 0.00 0.00 1.00
!   <-   Euler angles  (degrees)  ->  <- pat. ctr.   ->  <- deformation tensor in column-major form->
!
 anglefiletype = 'orientations',
! 'tsl' or 'hkl' Euler angle convention parameter
 eulerconvention = 'tsl',
! name of EBSD master output file; path relative to EMdatapathname
 masterfile = 'master.h5',
! if superimposeNBeams is set to .TRUE., then the EMEBSD program will superimpose the result
! of the EMEBSDNBeams program onto the simulated EBSP; the EBSP will be in the red channel
! of the tiff file and the NBeams result in the green and blue channels; you should also set
! the superimposeTIFF filename ... This requires that the EMEBSDNBeams program has been executed
! first.
 superimposeNBeams = .FALSE.,
! filename without extension !!
 superimposeTIFF = 'undefined',
! name of output file; path relative to EMdatapathname
 datafile = 'EBSDout.h5',
! bitdepth '8bit' for [0..255] bytes; 'float' for 32-bit reals; '##int' for 32-bit integers with ##-bit dynamic range
! e.g., '9int' will get you 32-bit integers with intensities scaled to the range [ 0 .. 2^(9)-1 ]; 
! '17int' results in the intensity range [ 0 .. 2^(17)-1 ]
 bitdepth = '8bit',
 ! incident beam current [nA]
 beamcurrent = 150.0,
! beam dwell time [micro s]
 dwelltime = 100.0,
! include Poisson noise ? (y/n) (noise will be applied *before* binning and intensity scaling)
 poisson = 'n',
! binning mode (1, 2, 4, or 8)
 binning = 1,
! should we perform an approximate computation that includes a lattice distortion? ('y' or 'n')
! This uses a polar decomposition of the deformation tensor Fmatrix which results in
! an approcimation of the pattern for the distorted lattice; the bands will be very close
! to the correct position in each pattern, but the band widths will likely be incorrect.
 applyDeformation = 'n',
! if applyDeformation='y' then enter the 3x3 deformation tensor in column-major form
! the default is the identity tensor, i.e., no deformation
 Ftensor = 1.D0, 0.D0, 0.D0, 0.D0, 1.D0, 0.D0, 0.D0, 0.D0, 1.D0,
! intensity scaling mode 'not' = no scaling, 'lin' = linear, 'gam' = gamma correction
 scalingmode = 'not',
! gamma correction factor
 gammavalue = 1.0,
!=======================
! if the 'makedictionary' parameter is 'n', then we have the normal execution of the program
! if set to 'y', then all patterns are pre-processed using the other parameters below, so that
! the resulting dictionary can be used for static indexing in the EMEBSDDI program...
! these parameters must be taken identical to the ones in the EMEBSDDI.nml input file to have 
! optimal indexing...
 makedictionary = 'n',
! should a circular mask be applied to the data? 'y', 'n'
 maskpattern = 'n',
 ! mask radius (in pixels, AFTER application of the binning operation)
 maskradius = 240,
! hi pass filter w parameter; 0.05 is a reasonable value
 hipassw = 0.05,
! number of regions for adaptive histogram equalization
 nregions = 10,
!=======================
! number of threads (default = 1)
 nthreads = 1,
 /
```
For most of the parameters above, the single comment line preceeding the parameter is sufficiently clear. The first group of parameters covers the detector geometry and characteristics, including the tilt, pixel size, number of pixels, distance to sample, pattern center coordinates, binning mode, the rotation of the sample around the RD direction, and whether or not to include a circular mask. The lens distortion parameter is typically kept at zero, but a small value could be entered if you have actually measured the distortion. Then the master pattern file must be entered; note that in earlier versions of EMsoft, the Monte Carlo and master pattern files were separate files, so there were two entries.  In this  version (EMsoftOO 6.0) we have removed one of these parameters. At this point you can also set the range of energies you want to have contribute to the patterns (based on the energy range of the master pattern file). Then you enter the file name for the Euler angle input file (format described below) along with the rotation convention (TSL vs. HKL). 

Next you enter the output file name *datafile* (which will be an HDF5 file), along with the data type of the patterns.  There are three different formats available: *8bit*, which produces images with intensities in the range [0..255]; *float*, which produces images with 4-byte floating point intensity values; and a flexible 4-byte integer where you can define how many bits are relevant.  For instance, if you specify *6int*, your intensities will be scaled to integers in the range [0..2^(6)-1], for *12int*, the range is [0..2^(12)-1] and so on.

*beamcurrent* and *dwelltime* are not really important but they should both be different from zero; the actual values are not relevant. 

Then we have a few parameters dealing with deformation.  When the *applyDeformation* parameter is set to *y*, the user can define a deformation tensor *Ftensor* as a set of 9 numbers in column-major form.  In this case, the *anglefiletype* parameter should be set to *orientations*, indicating that there are only orientations in the *anglefile* (see below). The deformation defined by *Ftensor* is then applied to every pattern for which an orientation is specified in the *anglefile*.  If *anglefiletype* is set to *orpcdef* (which stands for orientations, pattern center and deformation), then the *Ftensor* parameter is ignored and each pattern will be computed for the orientation, pattern center location, and deformation specified in the *anglefile*.

Then we have the output scaling, which means that the output intensities are according to a linear scale or a gamma scale; for gamma scaling, use *scalingmode=gam* and set *gammavalue* to 0.33.  Then decide how many threads you want to use for the simulation, save the file, and execute the program using

```fortran
EMEBSD filename.nml
```

The next block of parameters deals with a pattern dictionary; EMEBSD can be used to pre-compute a dictionary of EBSD patterns that can then be used by the *EMDI* program for static indexing. Set *makedictionary* to *y*, optionally apply a circular mask, and set the high pass filter (*hipassw*) and number-of-regions (*nregions*) parameters used by the adaptive histogram equalization pre-processing step.  Appropriate values for these two parameters depend on the quality of the experimental patterns and can be determined by means of the *EMEBSDDIpreview* program.  The same parameters should then be used in the actual *EMDI* indexing run.

Finally, *nthreads* sets the number of parallel threads to be used for the pattern simulations.

The Euler angle input file *anglefile* must have a basic structure as follows when *anglefiletype* is set to *orientations*:

```fortran
eu
3
0.0, 0.0, 0.0
120.0, 45.0, 60.0
90.0, 20.0, 15.0
```
The first line tells the program that the data is in Euler angle format (Bunge convention), the second line defines how many orientation triplets are contained in the file, and this is followed by the actual triplets in degrees and separated by commas.

When *anglefiletype* is set to *orpcdef*, then this file must have 15 entries per line instead of just 3. As specified in the comments above, each line has the following entries:

```fortran
55.551210  58.856774  325.551210  0.0  0.0  15000.0  1.00 0.00 0.00 0.00 1.00 0.00 0.00 0.00 1.00
<-   Euler angles  (degrees)  ->  <- pat. ctr.   ->  <- deformation tensor in column-major form->
```

Note that the present approach implements the distortion during the pattern interpolation from the master pattern, which is an approximation;  all the zone axes will be at the correct locations, but higher order Laue zone lines and such may not be exactly correct (that would require computing the pattern for a general triclinic unit cell, which would be quite time consuming). An example application of this program can be found in the following paper: [C. Zhu and M. De Graef, "EBSD Pattern Simulations for an Interaction Volume Containing Lattice Defects", Ultramicroscopy, **218**:113088 (2020)](https://doi.org/10.1016/j.ultramic.2020.113088)

There are two parameters that can be used to generate EBSPs that are overlapped with an image representing the number of diffracted beams used in the dynamical calculation for each beam direction.  This is represented by another master pattern generated by the *EMEBSDNBeams* program (see separate help file).  The parameters are *superimposeNBeams*, which must be set to .TRUE. if this mode is to be used for the EBSP computation. The second parameter, *superimposeTIFF* represents the prefix used for the TIFF images that will be generated, one for each orientation in the *anglefile*.  The standard EBSD pattern is placed in the red channel, and the NBeams pattern in the green and blue channels.  The result is a color pattern that represents in teal the regions, mostly around zone axes, where the number of beams is large.  The actual min and max values of the number of beams at each accelerating value can be found in the *minbeams* and *maxbeams* data sets generated by the *EMEBSDNBeams* program. An example color image for Aluminum at 10k, Euler angles (120.0°, 45.0°, 60.0°), and the default pattern center etc. values is shown below. The number of beams in the dynamical computation has a range from 6-32 at 10 kV to 11-37 at 5 kV. It is clear that the number of beams in the simulation is larger around zone axes, as expected.

![EBSP with superimposed NBeams image (teal) for Aluminum at 10keV](images/EBSP-Al.jpeg)\
