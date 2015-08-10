## Overview

<p align="justify">
The <i>norama-view</i> software is designed to offer an interface for equirectangular mapping image rectilinear view. It allows to navigate on the mapping as if it was projected on a sphere in order to remove mapping distortions. This viewer can be considered as a gnomonic viewer for equirectangular mappings.
</p>

## Usage

<p align="justify">
The <i>norama-view</i> software expects the following arguments and parameters. Starting with the stream arguments and parameters : 
</p>

    --input -i

    Path to the equirectangular mapping image to display.

<p align="justify">
Parallelization arguments and parameters : 
</p>

    --threads -t

    This parameter is used to override the default thread count for
    performence improvement.

<p align="justify">
The following optimization arguments and parameters can be considered : 
</p>

    --scale -s

    This parameter allows to decrease, or increase, the size of the
    display buffer. This can be used to decrease the computation
    load.

    --width -x, --height -y

    Those parameters allow to manually specify the screen resolution
    that imply the size of the display buffer.

<p align="justify">
Finally, the help switch is : 
</p>

    --help -h

    Display minimal usage summary.

<p align="justify">
The screen resolution can be manually set because <i>norama-view</i> does not manage multi-screen plateforms.
</p>

## Demonstration

<p align="justify">
Considering the following equirectangular mapping <a href="http://totm.ch/"><i>(copyright (c) Didier Mouron under CC BY-SA license)</i></a> captured using an <a href="http://www3.elphel.com/eyesis-4pi">Eyesis4Pi</a> camera : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_3/norama-view/equirectangular.jpg?raw=true" width="512"> 
</p>

<p align="justify">
the viewer allows to navigates through mouse as if the mapping where projected on a sphere surrounding the point of view as illustrated on the following image : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_3/norama-view/viewer-capture.jpg?raw=true" width="512"> 
</p>

<p align="justify">
In order to move the point of view, the mouse has to be moved maintaining the left click. Using the right click and moving the mouse vertically allows to change the field of view. The <i>R</i> key can be used to reset both point and field of view when <i>F</i> key only resets the field of view to its default value.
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