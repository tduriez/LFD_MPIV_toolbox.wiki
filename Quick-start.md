# Achieve a standard cumulative cross-correlation

By default LFD_MPIV achieves a cumulative cross-correlation with 3 passes at 64x64, 32x32 and 16x16 interrogation windows sizes (pixels).
So if you have a CXD file (if not download the test directory), you will be returned a single data structure containing the flow-field obtained by averaging all cross-correlation. If the CXD file is named `my_cxd_file.cxd`, then you can obtain a result by typing:


`data=LFD_MPIV_CommandLine(my_cxd_file.cxd);`

Also a mat-file named with the date and time `-data.mat` will be created.
This structure contains x, y, and z matrices, as well as u, v, and w vector fields.

### Deactivate cumulative cross-correlation

LFD_MPIV has cumulative cross-correlation activated by default because of the [design purpose of the toolbox]. Nonetheless it is only an option, and can be deactivated manually by appending the correct option in the command:

`data=LFD_MPIV_CommandLine(my_cxd_file.cxd,'cumulcross',0);`

Potentially, you can change default options by editing the `private/default_parameters.m` file, with caution.

# Use the graphical user interface

## Why use the interface ?

All functionalities of the Toolbox are better leveraged using the interface to set them. This includes preparing tomographic reconstruction, phase averaging, region of interest selection and masking (future release or development branch). 

## How ?

`> options=LFD_MPIV_Interface`

## Ok Nice interface. What now ?

The interface is a configuration tool. Here are some steps:
- Open a directory where you have your CXD files.
- Select a CXD file you want to treat.
- Set all options
- Push add to list
- Repeat with other CXD file

Then you can either directly launch the PIV, either exit and use the options structure:

`> LFD_MPIV_CommandLine(options)`

Note that all information necessary to treat each CXD file is included in the option structure array (one option structure per CXD file). You can have a list of options and explanation by typing:

`help LFD_MPIV_parameters`

# Achieve a tomography

Just make sure all CXD files belonging tp the same 3D data set have the same export name and the correct height value. When selecting multiple CXD files, you can assign to all the same options and you can give an array of height for all of them at the same time when adding to the task pile.

# Achieve phase reconstruction

This is done in the Synchro Settings of the Interface. You can declare the acquisition frequency and the actuation frequency. Alternatively, you can provide a folder with mat-files containing the TTL recording of the acquisition synchronization and the actuation frequency. Then provide the number of phases needed. The software will determine to which bin belong each image pair and perform cumulative cross-correlation for all image pairs belonging to the same bin.

 