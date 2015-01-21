## Overview

The _norama-invert_ software offers the possibility to perform invert operation of every projection implemented in the _norama-direct_ software. As a result, it usage is stricly the same as the _norama-direct_ software except that input and output role of the considered images is swapped.

## Usage

The _norama-invert_ software expects the following switches, arguments and parameters. Starting with the execution switches : 

    --generic -N

    This swicth indicates that the libgnomonic generic projection has
    to be used. It follows that an equirectangular tile is provided as 
    output. If this switch is given, the following parameters have to be
    given : 

        --eqr-width, --eqr-height (or --seed), --map-width, --map-height,
        --sight-x, --sight-y, --tile-x, --tile-y, --azimuth, --elevation, 
        --roll, --focal, --pixel

    in order to perform the projection.

    --elphel -E

    This switch indicates that the libgnomonic Elphel-specific projection
    has to be used. It follows that an equirectangular tile is provided
    as output. If this switch is given, the following parameters have to
    be given : 

        --eqr-width, --eqr-height (or --seed), --map-width, --map-height,
        --sight-x, --sight-y, --tile-x, --tile-y, --azimuth, --heading,
        --elevation, --roll, --focal, --pixel

    in order to perform the projection.

    --center -T

    This switch indicates that the libgnomonic center-specific projection
    has to be used. It follows that an equirectangular tile is provided
    as output. If this switch is given, the following parameters have to
    be given : 

        --eqr-width, --eqr-height (or --seed), --map-width, --map-height,
        --tile-x, --tile-y, --azimuth, --elevation, --roll, --focal,
        --pixel

    in order to perform the projection.

    --complete -P

    This switch indicates that the libgnomonic apperture-specific
    projection has to be used. It follows that an entire equirectangular
    mapping is provided as output. If this switch is given, the following
    parameters have to be given : 

        --eqr-width, --eqr-height (or --seed), --azimuth, --elevation, 
        --roll, --apperture

    in order to perform the projection.

    --force-rgb -F

    This switch force the input image to be interpreted as a three
    chromatic layers image. It means that even a transparency channel
    is provided with the input image, it will not be used.

    --clear -C

    This switch indicates that the output buffer has to be initialized
    befor projection. If a seed image is provided, it is then erased.
    The clear color is set using : 

        --red, --green, --blue

    parameters.

The stream arguments and parameters are : 

    --input -i

    Path of the input rectilinear image.

    --output -o

    Path of the output equirectangular image, tile or entire mapping.

    --seed -s

    Path of the equirectangular image to use as seed of the output  
    equirectangular image. This allows to initialize the equirectangular
    image in case the input image provides an alpha channel.

    --eqr-width -k, --eqr-height -l

    Size, in pixels, of the output equirectangular image to create. If a seed is
    specified, those parameters are ignored.

    --map-width -W, --map-height -H

    When an equirectangular tile is considered as output, the size, in pixels,
    of the entire mapping from which it belong to has to be given through
    those parameters.

    --tile-x -X, --tile-y -Y

    When an equirectangular tile is considered as output, the position, in
    pixels, of the top-left corner of the tile in the entire mapping has to
    be given through those parameters.

Considering the projection arguments and parameters : 

    --apperture -u

    Apperture angle, in degrees, of the projection. This parameter is
    only considered by the apperture-specific algorithm.

    --sight-x -x, --sight-y -y

    Position on rectilinear tile, in floating pixels, of the center of the
    gnomonic projection.

    --azimuth -a, --heading -d, --elevation -e, --roll -r

    Angular positions, in degrees, of the gnomonic projection center
    according to the mapped sphere. The heading angle has to be 
    considered as an azimuth angle correction and it is only considered 
    by the Elphel-specific projection.

    --focal -f

    Focal length of the recilinear input image, view as a virtual camera
    sensor, given in millimeters.

    --pixel -p

    Pixel size of the rectilinear input image, view as a virtual camera
    sensor, given in millimeter and assumed to be identical in both
    directions.

The interpolation method arguments and parameters are :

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

For the demonstration, we consider the following equirectangular mapping [_(copyright (c) Didier Mouron under CC BY-SA license)_](http://totm.ch/) captured using an [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) camera : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v1_0/norama-invert/equirectangular.jpg?raw=true" width="512"> 
</p>

The goal is here to use both _norama-direct_ and _norama-invert_ softwares to perform an edition of the mapping in the area where mapping distortions are the worst. The idea is to remove the tripod of the camera. The following rectilinear image is then computed with an _elevation_ angle of minus _90_ degrees : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v1_0/norama-invert/rectilinear.jpg?raw=true" width="256"> 
</p>

The tripod removal is performed on the rectilinear image, that cancel the distortion of the mapping, as illustrated on the following image : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v1_0/norama-invert/rectilinear-edit.jpg?raw=true" width="256"> 
</p>

Using the _norama-invert_ software, the edited rectilinear image is considered as input image and is drawn back in the original mapping : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v1_0/norama-invert/equirectangular-edit.jpg?raw=true" width="512"> 
</p>

For this last operation, the original equirectangular mapping is considered as output image seed. As a result, it is not necessary to provide the output image resolution, implicitly given by the seed image. Moreover, the invert projection parameters are the strict same as the parameters used for rectilinear image computation.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make build [OPENMP=false]

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall
