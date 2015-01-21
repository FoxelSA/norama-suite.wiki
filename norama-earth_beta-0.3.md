## Overview

## Usage

The _norama-earth_ software expects the following arguments and parameters. Starting with the stream arguments and parameters : 

    --input -i

    Path of the equirectangular input image file.

    --output -o

    Path of the equirectangular output image file.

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

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make build [OPENMP=false]

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall