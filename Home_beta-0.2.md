## Overview - norama-suite 0.2 (v0.2)

This software suite offers tools for numerical panoramas manipulation. Mainly based on equirectangular mappings, the _norama-suite_ tools are each designed to solve a single task on panoramas, in order to maintain a good modularity of the suite. A typical example is given by rectilinear mappings extraction from a entire equirectangular mapped image.

## Presentation

Each tool of the norama-suite are presented here considering the problem they solve as their documentation framework. A page is dedicated for each tool provided by the norama-suite.

Presentation : projection tools

* [norama-eqr2gnomo](norama-eqr2gnomo_beta 0.2) <br>
* [norama-gnomo2eqr](norama-gnomo2eqr_beta 0.2) <br>
* [norama-tile2gnomo](norama-tile2gnomo_beta 0.2)

Presentation : transformation tools

* [norama-rotate](norama-rotate_beta 0.2)

## Development

The _norama-suite_ current release is 0.1 (v0.1). The master branch contains the current beta version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

The norama-suite comes with the following dependencies : 

* __OpenCV 2.4.6__

and the following provided sub-modules : 

* __libgnomonic 0.1 (v0.1)__ <[libgnomonic repository](https://github.com/FoxelSA/libgnomonic/tree/v0.1)>

* __libinter 0.1 (v0.1)__ <[libinter repository](https://github.com/FoxelSA/libinter/tree/v0.1)>

Documentation is build using doxygen.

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