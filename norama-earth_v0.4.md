## Overview

<p align="justify">
The <i>norama-earth</i> software performs queries on <i>libcsps</i> in order to rectify panoramas according to local earth frame. In other words, this software takes advantage of orientation tracking of the camera through inertial devices in order to standardize orientation of the panoramas. Standardized panoramas are then more easy to use in advanced contexts.
</p>

## Usage

<p align="justify">
The <i>norama-earth</i> software expects the following arguments and parameters. Starting with the stream arguments and parameters : 
</p>

    --input -a

    Path of the equirectangular input image file.

    --output -b

    Path of the equirectangular output image file.

<p align="justify">
CSPS related arguments and parameters : 
</p>

    --path -p

    Path to CSPS directory structure.

    --cam-tag -c, --cam-mod -m

    CSPS-tag of the camera device and CSPS-module to consider for
    query on CSPS, respectively.

    --imu-tag -i, --imu-mod -s

    CSPS-tag of the IMU device and CSPS-module to consider for query
    on CSPS, respectively.

    --second -u, --micro-second -v

    Second and micro-second parts of the timestamp used to perform
    the query on orientation that correspond to panorama capture
    time.

<p align="justify">
Interpolation method arguments and parameters : 
</p>

    --interpolation -n

    Interpolation method to use for output image computation. The
    possible methods are : 

        bilinearf | bicubicf | bipenticf | bihepticf

    given in growing complexity order.

<p align="justify">
Image exportation options arguments and parameters are : 
</p>

    --export -q

    Depending on the image exportation format, the parameter is
    interpreted as exportation option. If output format is JPEG, the
    parameter is interpreted as the quality (0-100). If the output
    format is PNG, the parameter is interpreted as the compression
    factor. For other format, this parameter is simply ignored.

<p align="justify">
The parallelization arguments and parameters are : 
</p>

    --threads -t

    This parameter is used to override the default thread count for
    performence improvement.

<p align="justify">
Finally, the help switch is : 
</p>

    --help -h

    Display minimal usage summary.

## Demonstration

<p align="justify">
To illustrate the software results, we consider two panoramas coming from the same capture session at Geneva city using an <a href="http://www3.elphel.com/eyesis-4pi">Eyesis4Pi</a> mounted on a care. The following image gives the first selected panorama : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_3/norama-earth/raw-1.jpg?raw=true" width="512"> 
</p>

<p align="justify">
when the following image gives the panorama taken ten seconds after the previous one : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_3/norama-earth/raw-2.jpg?raw=true" width="512"> 
</p>

<p align="justify">
One can see that the panorama are attached to the camera and then to the car on which it is fixed. As a results, the reference frame is the relative frame provided by the car. This can be seen on the equirectangular mapping on which the car as the same position even after the curve.
</p>

<p align="justify">
Using orientation tracking provided by <i>libcsps</i>, both panoramas are attached to earth local frame. The following image gives the first selected panorama after software correction : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_3/norama-earth/earth-1.jpg?raw=true" width="512"> 
</p>

<p align="justify">
The following image gives the same for the second selected panorama : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_3/norama-earth/earth-2.jpg?raw=true" width="512"> 
</p>

<p align="justify">
After orientation standardization through earth local frame alignment, the car is no longer taken as reference frame. The middle of corrected equirectangular mappings points always toward the north.
</p>

## Compilation

<p align="justify">
The software binary can be build using its specific makefile by simply typing in its base directory :
</p>

    $ make clean && make build [OPENMP=false]

<p align="justify">
The binary is placed in the local bin directory and is not copied in the main bin directory. To generate the documentation, use the command : 
</p>

    $ make clean-documentation && make documentation

<p align="justify">
To install or uninstall the binaries on the local computer, use the commands : 
</p>

    # make install
    # make uninstall