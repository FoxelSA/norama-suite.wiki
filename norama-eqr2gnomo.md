## Overview

The norama-eqr2gnomo software provides the possibility to extract rectlinear mapping from equirectangular panorama mapping. The software takes the full equirectangular image and create a image file that contains the extracted rectlinear mapping.

## Usage

The norama-eqr2gnomo can be used with the following parameters :

	--equirectangular -e
	
	The path of the equirectangular image file. Default is [input.png]
&nbsp;

	--gnomonic -g
	--width -w
	--height -t
	--nadir-horizontal -u
	--nadir-vertical -v
	--apperture-horizontal -a
	--apperture-vertical -b
	--interpolation -i


## Demonstration

The software results are illustrated using the following equirectangular mapping of a panorama taken with the [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) _(copyright (c) Didier Mouron under CC BY-SA license)_ : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/img/demo_equirectangular.jpg?raw=true"height="256" width="512"> 
</p>

Considering specific angular and apparture parameters, a rectilinear mapping is extracted through gnomonic reprojection :

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/img/demo_rectilinear.jpg?raw=true"height="256" width="256"> 
</p>

Any kind of angular parameters, in the defined ranges, can be used to extract rectilinear mapping.

## Compilation

The software binary can be build using its specific makefile by simply typing :

	make clean && make all

The binary is placed in the local bin directory and is not copied in the norama-suite main bin directory.