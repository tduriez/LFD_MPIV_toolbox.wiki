LFD_MPIV_Toolbox came from the frustration to have to save microfluidic particle images in the proprietary Hamamatsu format (CXD), export them to TIFF, import them in the proprietary PIV software of the LAB, achieve PIV, import results to MATLAB and then achieve tomography reconstruction and phase averaging. The whole process took days, mainly used to copy the images.

The idea behind the tollbox is to never leave MATLAB.
The toolbox can:
- Read CXD (single and double frame)
- Prepare the frames to intercorrelate
- Cut, rotate, flip images
- Remove background
- Class images per phase and slice
- Achieve cumulative cross-correlation of relevant image pairs
- Ouput a 3D, phase reconstructed data matrix

The toolbox can't:
- import other type of images
- any other thing which is not listed above

The toolbox has been hacked from the [PIVlab Toolbox](http://pivlab.blogspot.com), which would probably be a better choise for a general purpose PIV tool.