## Overview - norama-suite 0.2

This software suite offers tools for numerical panoramas manipulation. Mostly designed for equirectangular mappings, its role is to provide an interface to _libgnomonic_ and its algorithms. It then offers an interface to projection and transformation features implemented in the gnomonic library. Il also comes with a panorama viewer to complete the suite.

## Presentation

Each tool of the _norama-suite_ are presented here considering the problem it solves as its documentation framework. The following pages are related to gnomonic projections and their implemented inverses : 

* [norama-direct](norama-direct_v0.2)
* [norama-invert](norama-invert_v0.2)

The following page documents the interface to mappings rotation transform : 

* [norama-rotate](norama-rotate_v0.2)

Finally, the suite comes with a panorama viewer documented on the following page : 

* [norama-view](norama-view_v0.2)

More information about frame and rotation matrix used in projection and transformation algorithms can be found in the _libgnomonic_ documentation.

## Development

The _norama-suite_ current release is 0.2 (v0.2). The master branch contains the current beta version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

The _norama-suite_ comes with the following package (Ubuntu 14.04 LTS) dependencies : 

* __build-essential__
* __libx11-dev__
* __libgtk2.0-dev__

and the following external dependencies : 

* __OpenCV 2.4.9__ <[OpenCV repository](http://sourceforge.net/projects/opencvlibrary/files/opencv-unix/2.4.9/)>

and the following provided sub-modules : 

* __libgnomonic 0.2.1__ <[libgnomonic repository](https://github.com/FoxelSA/libgnomonic/tree/v0.2.1)>

* __libinter 0.2__ <[libinter repository](https://github.com/FoxelSA/libinter/tree/v0.2)>

Documentation is built using doxygen.

## Compilation

To clone the repository, use the command : 

    $ git clone https://github.com/FoxelSA/norama-suite.git --recursive
    $ cd norama-suite
    $ git checkout v0.2

To build the binaries using make, use the command : 

    $ make clean && make [OPENMP=false]

To install or uninstall the binaries on the local computer, use the command : 

    # make install
    # make uninstall

To generate the documentation, use the command : 

    $ make documentation

When documentation is generated, the previous one is preliminary removed.