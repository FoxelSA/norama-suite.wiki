## Overview

The _norama-direct_ software allows to performs gnomonic projections to extract rectilinear images from equirectangular mapping of tile of equirectangular mapping. This software is a front-end to the projection algorithms offers by _libgnomonic_.

According to parameters and swicthes, the software can extract rectilinear from tile or entire mapping using different way of specifying the projection parameters.

## Usage

The _norama-direct_ software expects the following switches, arguments and parameters. Starting with the execution switches : 

    --generic -N

    This swicth indicates that the libgnomonic projection projection
    has to be used. It follows that an equirectangular tile is waited
    as input.

    --elphel -E

    This switch indicates that the libgnomonic Elphel-specific projection
    has to be used. It follows that an equirectangular tile is waited
    as input.

    --center -T

    This switch indicates that the libgnomonic center-specific projection
    has to be used. It follows that an equirectangular tile is waited
    as input.

    --complete -P

    This switch indicates that the libgnomonic apperture-specific
    projection has to be used. It follows that an entire equirectangular
    mappign is waited as input.

    --force-rgb -F

    This switch force the input image to be interpreted as three
    chromatic layers image. It means that even transparency channel
    is provided with the input image, it will not be used.

    --clear -C

    This switch indicates that the output buffer has to be initialized
    befor projection. If a seed image is provided, it is then erased.
    The clear color is set using : 

        --red, --green, --blue

    parameters.

The stream arguments and parameters are : 

    --input -i

    Path of the input equirectangular image, tile or entire mapping.

    --output -o

    Path of the output rectilinear image.

    --seed -s

    Path of the rectilinear image to use as seed of the output rectilinear 
    image. This allows to initialize the rectilinear image in case the
    input image provides an alpha channel.

    --rect-width -k, --rect-height -l

    Size, in pixel, of the output rectilinear image to create. If a seed is
    specified, those parameters are ignored.

    --map-width -W, --map-height -H

    When an equirectangular tile is considered as input, the size, in pixels,
    of the entire mapping from which it come from, has to be given through
    those parameters.

    --tile-x -X, --tile-y -Y

    When an equirectangular tile is considered as input, the position, in
    pixels, of the top-left corner of the tile in the entire mapping has to
    be given through those parameters.

Considering the projection configuration arguments and parameters : 


The interpolation method arguments and parameters are :

    --interpolation -n

    Interpolation method to use for output image computation. The possible
    methods are : 

        bilinearf | bicubicf | bipenticf | bihepticf

    given in growing complexity order.

Finally, the help switch is : 

    --help -h

    Display minimal usage summary.

## Demonstration