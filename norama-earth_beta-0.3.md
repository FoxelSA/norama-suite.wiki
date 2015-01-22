## Overview

The _norama-earth_ software performs queries on _libcsps_ in order to rectify panoramas according to local earth frame. In other words, this software takes advantage of orientation tracking of the camera through inertial devices in order to standardize orientation of the panoramas. Standardized panoramas are then more easy to use in more complex background.

## Usage

The _norama-earth_ software expects the following arguments and parameters. Starting with the stream arguments and parameters : 

    --input -a

    Path of the equirectangular input image file.

    --output -b

    Path of the equirectangular output image file.

CSPS related arguments and parameters : 

    --path -p

    Path to the CSPS directory structure containing CSPS processed data.

    --cam-tag -c, --cam-mod -m

    CSPS-tag of the camera device and CSPS-module to consider for query
    on CSPS, respectively.

    --imu-tag -i, --imu-mod -s

    CSPS-tag of the IMU device and CSPS-module to consider for query on 
    CSPS, respectively.

    --second -u, --micro-second -v

    Second and micro-second parts of the timestamp used to perform the
    query on orientation that correspond to panorama capture time.

Interpolation method arguments and parameters :

    --interpolation -n

    Interpolation method to use for output image computation. The possible
    methods are : 

        bilinearf | bicubicf | bipenticf | bihepticf

    given in growing complexity order.

The parallelization arguments and parameters are : 

    --threads -t

    This parameter is used to override the default thread count for
    performence improvement.

Finally, the help switch is : 

    --help -h

    Display minimal usage summary.

## Demonstration

To illustrate the software results, we consider two panoramas coming from the same capture session at Geneva city using an [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) mounted on a care. The following image gives the first selected panorama : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_3/norama-earth/raw-1.jpg?raw=true" width="512"> 
</p>

when the following image gives the panorama taken ten seconds after the previous one : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_3/norama-earth/raw-2.jpg?raw=true" width="512"> 
</p>

One can see that the panorama are attached to the camera and then to the car on which it is fixed. As a results, the reference frame, according to earth local frame, is the relative frame provided by the car. This can be seen on the equirectangular mapping on which the car as the same position even after the curve.

Using orientation tracking through _libcsps_ through _norama-earth_ software, both panoramas are attached to earth local frame. The following image gives the first selected panorama after software correction : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_3/norama-earth/earth-1.jpg?raw=true" width="512"> 
</p>

The following image gives the same for the second selected panorama : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_3/norama-earth/earth-2.jpg?raw=true" width="512"> 
</p>

After orientation standardization through earth local frame alignment, one can see that the car is no more taken as reference frame and that the middle of each corrected equirectangular mappings point toward north direction.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make build [OPENMP=false]

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall