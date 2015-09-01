## Overview - norama-suite 0.3 (v0.3.1)

<p align="justify">
This software suite offers tools for numerical panoramas manipulation. Mostly designed for equirectangular mappings, its role is to provide an interface to <i>libgnomonic</i> and its algorithms. It then offers an interface to projection and transformation features implemented in the gnomonic library. The <i>norama-suite</i> is also interfaced with <i>libcsps</i> in order to take advantage of camera motion tracking to operate and align panoramas on earth. It also comes with a panorama viewer to complete the suite.
</p>

## Presentation

<p align="justify">
Each tool of the <i>norama-suite</i> are presented here considering the problem it solves as its documentation framework. The following pages are related to gnomonic projections and their implemented inverses : 
</p>

* [Gnomonic projections - norama-direct](norama-direct_v0.3) - [(v0.3.1)](norama-direct_v0.3.1)
* [Inverted gnomonic projections - norama-invert](norama-invert_v0.3) - [(v0.3.1)](norama-invert_v0.3.1)

<p align="justify">
Because the suite is interfaced with <i>libcsps</i>, it is able to take advantage of camera motion and orientation tracking. The following software computes panoramas that are aligned with earth local frame : 
</p>

* [Panorama earth alignment - norama-earth](norama-earth_v0.3) - [(v0.3.1)](norama-earth_v0.3.1)

<p align="justify">
The following page documents the interface to mappings rotation transform : 
</p>

* [Equirectangular mapping rotation - norama-rotate](norama-rotate_v0.3) - [(v0.3.1)](norama-rotate_v0.3.1)

<p align="justify">
Finally, the suite comes with a panorama viewer documented on the following page : 
</p>

* [Panorama viewer - norama-view](norama-view_v0.3)

<p align="justify">
More information about frame and rotation matrix used in projection and transformation algorithms can be found in the <a href="htps://github.com/FoxelSA/libgnomonic/wiki"><i>libgnomonic</i></a> documentation.
</p>

## Development

<p align="justify">
The <i>norama-suite</i> current release is 0.3.1 (v0.3.1). The master branch contains the current beta version. Read the <a href="https://github.com/FoxelSA/norama-suite/wiki/Development">development logs</a> for more information and documentation about the current state of the master branch.
</p>

## Dependencies

<p align="justify">
The <i>norama-suite</i> comes with the following package (Ubuntu 14.04 LTS) dependencies : 
</p>

* __build-essential__
* __libx11-dev__
* __libgtk2.0-dev__

<p align="justify">
the following external dependencies : 
</p>

* __OpenCV 2.4.9__ <[OpenCV repository](http://sourceforge.net/projects/opencvlibrary/files/opencv-unix/2.4.9/)>

<p align="justify">
and the following provided sub-modules : 
</p>

* __libgnomonic 0.4.1__ <[libgnomonic repository](https://github.com/FoxelSA/libgnomonic/tree/v0.4.1)>

* __libcsps 0.3__ <[libcsps repository](https://github.com/FoxelSA/libcsps/tree/v0.3)>

* __libinter 0.3__ <[libinter repository](https://github.com/FoxelSA/libinter/tree/v0.3)>

<p align="justify">
Documentation is built using doxygen.
</p>

## Compilation

<p align="justify">
To clone the repository, use the command : 
</p>

    $ git clone https://github.com/FoxelSA/norama-suite.git --recursive
    $ cd norama-suite
    $ git checkout v0.3.1

<p align="justify">
To build sub-modules and binaries with make, use the command : 
</p>

    $ make clean-all && make [OPENMP=false]

<p align="justify">
To rebuild the binaries without rebuilding sub-modules : 
</p>

    $ make clean && make build [OPENMP=false]

<p align="justify">
To rebuild sub-modules only, use the command : 
</p>

    $ make clean-modules && make modules [OPENMP=false]

<p align="justify">
To generate the documentation, use the command : 
</p>

    $ make clean-documentation && make documentation

<p align="justify">
To install or uninstall the binaries on the local computer, use the commands : 
</p>

    # make install
    # make uninstall