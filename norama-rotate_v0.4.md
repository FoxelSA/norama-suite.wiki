## Overview

<p align="justify">
The <i>norama-rotate</i> software is used to apply a rotation transformation to the panoramic sphere represented by the equirectangular mapping. This operation is typically used to align the mapping to a specific frame such as local earth frame. The rotation is performed according to <i>libgnomonic</i> frame.
</p>

## Usage

<p align="justify">
The <i>norama-rotate</i> software expects the following arguments and parameters. Starting with the stream arguments and parameters : 
</p>

    --input -i

    Path of the equirectangular input image file.

    --output -o

    Path of the equirectangular output image file.

<p align="justify">
Rotation arguments and parameters : 
</p>

    --azimuth -a, --elevation -e, --roll -r

    Angles, in degrees, that define the rotation matrix.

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
    performance improvement.

<p align="justify">
Finally, the help switch is : 
</p>

    --help -h

    Display minimal usage summary.

## Demonstration

<p align="justify">
The software results are illustrated using the following equirectangular mapping of a panorama taken with an <a href="http://www3.elphel.com/eyesis-4pi">Eyesis4Pi</a> near the summit of the Jungfrau in Switzerland : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_3/norama-rotate/jungfrau-raw.jpg?raw=true" height="256" width="512"> 
</p>

<p align="justify">
Two angles are used to bring the scene horizon back on the horizon of the equirectangular mapping : an <i>elevation</i> angle of <i>18</i> degrees and a <i>roll</i> angle of <i>2</i> degrees. The obtained equirectangular mapping image is given below : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_3/norama-rotate/jungfrau-rotated.jpg?raw=true" height="256" width="512"> 
</p>

<p align="justify">
Rotation transformation on equirectangular mappings can also be used in other contexts, where a specific rotation is necessary as in frame alignment cases.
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