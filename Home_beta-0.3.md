## Overview - norama-suite 0.3

This software suite offers tools for numerical panoramas manipulation. Mostly designed for equirectangular mappings, its role is to provide an interface to _libgnomonic_ and its algorithms. It then offers an interface to projection and transformation features implemented in the gnomonic library. The _norama-suite_ is also interfaced with _libcsps_ in order to take advantage of camera motion tracking to operate panoramas. Il also comes with a panorama viewer to complete the suite.

## Presentation

Each tool of the _norama-suite_ are presented here considering the problem it solves as its documentation framework. The following pages are related to gnomonic projections and their implemented inverses : 

* [Gnomonic projections - norama-direct](norama-direct_beta 0.3)
* [Inverted gnomonic projections - norama-invert](norama-invert_beta 0.3)

Because the suite is interfaced with _libcsps_, it is able to take advantage of camera motion and orientation tracking. The following software computes panoramas that are aligned with earth local frame : 

* [Panorama earth alignment - norama-earth](norama-earth_beta 0.3)

The following page documents the interface to mappings rotation transform : 

* [Equirectangular mapping rotation - norama-rotate](norama-rotate_beta 0.3)

Finally, the suite comes with a panorama viewer documented on the following page : 

* [Panorama viewer - norama-view](norama-view_beta 0.3)

More information about frame and rotation matrix used in projection and transformation algorithms can be found in the [_libgnomonic_](https://github.com/FoxelSA/libgnomonic/wiki) documentation.

## Development

The _norama-suite_ current release is 0.3 (v0.3). The master branch contains the current beta version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

The _norama-suite_ comes with the following package (Ubuntu 14.04 LTS) dependencies : 

* __build-essential__
* __libx11-dev__
* __libgtk2.0-dev__

the following external dependencies : 

* __OpenCV 2.4.9__ <[OpenCV repository](http://sourceforge.net/projects/opencvlibrary/files/opencv-unix/2.4.9/)>

and the following provided sub-modules : 

* __libgnomonic 0.4__ <[libgnomonic repository](https://github.com/FoxelSA/libgnomonic/tree/v0.4)>

* __libcsps 0.3__ <[libcsps repository](https://github.com/FoxelSA/libcsps/tree/v0.3)>

* __libinter 0.3__ <[libinter repository](https://github.com/FoxelSA/libinter/tree/v0.3)>

Documentation is built using doxygen.

## Compilation

To clone the repository, use the command : 

    $ git clone https://github.com/FoxelSA/norama-suite.git --recursive
    $ cd norama-suite
    $ git checkout v0.3

To build sub-modules and binaries with make, use the command : 

    $ make clean-all && make [OPENMP=false]

To rebuild the binaries without rebuilding sub-modules : 

    $ make clean && make build [OPENMP=false]

To rebuild sub-modules only, use the command : 

    $ make clean-modules && make modules [OPENMP=false]

To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands : 

    # make install
    # make uninstall