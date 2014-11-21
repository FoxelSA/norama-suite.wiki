## Overview - norama-suite 0.1

This software suite offers tools for numerical panoramas manipulation. Mainly based on equirectangular mappings, the _norama-suite_ tools are each designed to solve a single task on panoramas, in order to maintain a good modularity of the suite. A typical example is given by rectilinear mappings extraction from a entire equirectangular mapped image.

## Presentation

Each tool of the _norama-suite_ are presented here considering the problem they solve as their documentation framework. A page is dedicated for each tool provided by the norama-suite.

Presentation : projection tools

* [norama-eqr2gnomo](norama-eqr2gnomo_v0.1) <br>
* [norama-gnomo2eqr](norama-gnomo2eqr_v0.1) <br>
* [norama-tile2gnomo](norama-tile2gnomo_v0.1)

Presentation : transformation tools

* [norama-rotate](norama-rotate_v0.1)

## Dependencies

The _norama-suite_ comes with the following package (Ubuntu 14.04 LTS) dependencies : 

* __libgtk2.0-dev__

the following external dependencies : 

* __OpenCV 2.4.9__ <[OpenCV repository](http://sourceforge.net/projects/opencvlibrary/files/opencv-unix/2.4.9/)>

and the following provided sub-modules : 

* __libgnomonic 0.1__ <[libgnomonic repository](https://github.com/FoxelSA/libgnomonic/tree/v0.1)>

* __libinter 0.1__ <[libinter repository](https://github.com/FoxelSA/libinter/tree/v0.1)>

Documentation is built using doxygen.

## Compilation

To clone the repository, use the command : 

    $ git clone https://github.com/FoxelSA/norama-suite.git --recursive
    $ cd norama-suite
    $ git checkout v0.1

To build the binaries using make, use the command : 

    $ make clean && make

To generate the documentation, use the command : 

    $ make documentation

When documentation is generated, the previous one is preliminary removed.