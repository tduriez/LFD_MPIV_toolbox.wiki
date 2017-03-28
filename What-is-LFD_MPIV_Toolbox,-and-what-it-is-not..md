## Context

LFD_MPIV_Toolbox came from the frustration to have to save microfluidic particle images in the proprietary Hamamatsu format (CXD), export them to TIFF, import them in the proprietary PIV software of the LAB, achieve PIV, import results to MATLAB and then achieve tomography reconstruction and phase averaging. The whole process took days, mainly wasted on copying information and using performing but outdated PIV Software. 

## Possibilities

The idea behind the toolbox is to never leave MATLAB.
The toolbox can:
- Read CXD (single and double frame).
- Prepare the frames to intercorrelate (phase determination, frame A and B assignment).
- Cut, rotate, flip images.
- Remove background.
- Achieve cumulative cross-correlation of relevant image pairs.
- Assign slices to multidimensional data structure.
- Output a 3D, phase reconstructed data matrix. On 16GB Ram, quadcore i7 computer, the process takes a bit less than two hours to reconstruct a 15 z-slices, 30 time-phases data set, with a total of around 6000 images pair.

Though it can perform other tasks, LFD_MPIV has been specifically designed to achieve fast phase-reconstructed 3D-tomography data sets of 2-Components double exposure PIV. This reflects in some choices made in the toolbox:

- FFT cross-correlation (arguably the fastest without using dedicated hardware).
- cumulative cross-correlation by default, for all image pair that fall in the same phase bin. Deactivating cumulative cross-correlation deactivate also phase averaging. Deactivating phase averaging performs a global cumulative cross-correlation. You can select an image index range for selective averaging, or delay average processing to later.

## Notable things LFD_MPIV can't do and aren't in the future plans
- import other type of images (until we buy new cameras).
- export data to other formats than mat-files. Maybe the project will be ported to python one day.
- performing more than very basic data visualization by itself.
- perform RT-PIV, unless you aim for 1 Hz (on good hardware) and don't care about resolution. Other projects do that much better.

The toolbox has been hacked from the [PIVlab Toolbox](http://pivlab.blogspot.com), which would probably be a better choice for a general purpose PIV tool.