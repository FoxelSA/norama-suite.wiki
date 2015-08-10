## Overview

<p align="justify">
The <i>norama-invert</i> software offers the possibility to perform invert operation of every projection implemented in the <i>norama-direct</i> software. As a result, its usage is strictly the same as the <i>norama-direct</i> software except that the input and output role of the considered images is swapped.
</p>

## Usage

<p align="justify">
The <i>norama-invert</i> software expects the following switches, arguments and parameters. Starting with the execution switches : 
</p>

    --generic -N

    This swicth indicates that the libgnomonic generic projection
    has to be used. It follows that an equirectangular tile is
    provided as output. If this switch is given, the following 
    parameters have to be given : 

        --eqr-width, --eqr-height (or --seed), --map-width, 
        --map-height, --sight-x, --sight-y, --tile-x, --tile-y, 
        --azimuth, --elevation, --roll, --focal, --pixel

    in order to perform the projection.

    --elphel -E

    This switch indicates that the libgnomonic Elphel-specific
    projection has to be used. It follows that an equirectangular
    tile is provided as output. If this switch is given, the 
    following parameters have to be given : 

        --eqr-width, --eqr-height (or --seed), --map-width, 
        --map-height, --sight-x, --sight-y, --tile-x, --tile-y,
        --azimuth, --heading, --elevation, --roll, --focal, --pixel

    in order to perform the projection.

    --center -T

    This switch indicates that the libgnomonic center-specific
    projection has to be used. It follows that an equirectangular
    tile is provided as output. If this switch is given, the 
    following parameters have to be given : 

        --eqr-width, --eqr-height (or --seed), --map-width, 
        --map-height, --tile-x, --tile-y, --azimuth, --elevation,
        --roll, --focal, --pixel

    in order to perform the projection.

    --complete -P

    This switch indicates that the libgnomonic apperture-specific
    projection has to be used. It follows that an entire 
    equirectangular mapping is provided as output. If this switch is
    given, the following parameters have to be given : 

        --eqr-width, --eqr-height (or --seed), --azimuth, 
        --elevation, --roll, --apperture

    in order to perform the projection.

    --force-rgb -F

    This switch force the input image to be interpreted as a three
    chromatic layers image. It means that even a transparency
    channel is provided with the input image, it will not be used.

    --clear -C

    This switch indicates that the output buffer has to be 
    initialized before projection. If a seed image is provided, it
    is then erased. The clear color is set using : 

        --red, --green, --blue

    parameters.

<p align="justify">
The stream arguments and parameters are : 
</p>

    --input -i

    Path of the input rectilinear image.

    --output -o

    Path of the output equirectangular image, tile or entire
    mapping.

    --seed -s

    Path of the equirectangular image to use as seed of the output  
    equirectangular image. This allows to initialize the 
    equirectangular image in case the input image provides an alpha
    channel.

    --eqr-width -k, --eqr-height -l

    Size, in pixels, of the output equirectangular image to create. 
    If a seed is specified, those parameters are ignored.

    --map-width -W, --map-height -H

    When an equirectangular tile is considered as output, the size, 
    in pixels, of the entire mapping from which it belong to has to
    be given through those parameters.

    --tile-x -X, --tile-y -Y

    When an equirectangular tile is considered as output, the
    position, in pixels, of the top-left corner of the tile in the
    entire mapping has to be given through those parameters.

<p align="justify">
Considering the projection arguments and parameters : 
</p>

    --apperture -u

    Apperture angle, in degrees, of the projection. This parameter
    is only considered by the apperture-specific algorithm.

    --sight-x -x, --sight-y -y

    Position on rectilinear tile, in floating pixels, of the center 
    of the gnomonic projection.

    --azimuth -a, --heading -d, --elevation -e, --roll -r

    Angular positions, in degrees, of the gnomonic projection center
    according to the mapped sphere. The heading angle has to be 
    considered as an azimuth angle correction and it is only 
    considered by the Elphel-specific projection.

    --focal -f

    Focal length of the rectilinear input image, view as a virtual 
    camera sensor, given in millimetres.

    --pixel -p

    Pixel size of the rectilinear input image, view as a virtual
    camera sensor, given in millimetre and assumed to be identical
    in both directions.

<p align="justify">
The interpolation method arguments and parameters are :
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
For the demonstration, we consider the following equirectangular mapping <a href="http://totm.ch/"><i>(copyright (c) Didier Mouron under CC BY-SA license)</i></a> captured using an <a href="http://www3.elphel.com/eyesis-4pi">Eyesis4Pi</a> camera : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_3/norama-invert/equirectangular.jpg?raw=true" width="512"> 
</p>

<p align="justify">
The goal is here to use both <i>norama-direct</i> and <i>norama-invert</i> softwares to perform an edition of the mapping in the area where mapping distortions are the worst. The idea is to remove the tripod of the camera. The following rectilinear image is then computed with an <i>elevation</i> angle of minus <i>90</i> degrees : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_3/norama-invert/rectilinear.jpg?raw=true" width="256"> 
</p>

<p align="justify">
The tripod removal is performed on the rectilinear image, that cancel the distortion of the mapping, as illustrated on the following image : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_3/norama-invert/rectilinear-edit.jpg?raw=true" width="256"> 
</p>

<p align="justify">
Using the <i>norama-invert</i> software, the edited rectilinear image is considered as input image and is drawn back in the original mapping : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_3/norama-invert/equirectangular-edit.jpg?raw=true" width="512"> 
</p>

<p align="justify">
For this last operation, the original equirectangular mapping is considered as output image seed. As a result, it is not necessary to provide the output image resolution, implicitly given by the seed image. Moreover, the invert projection parameters are the strict same as the parameters used for rectilinear image computation.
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
