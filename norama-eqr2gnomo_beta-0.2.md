## Overview - Beta 0.2

The _norama-eqr2gnomo_ software provides the possibility to extract rectlinear mappings from equirectangular mapped panorama image. The software takes the full equirectangular image and create a image file that contains the desired rectlinear mapping.

## Usage

The _norama-eqr2gnomo_ expect the following parameters that have each a default value. Starting with the stream parameters :

	--equirectangular -e
	
	Path of the equirectangular image file.

	--rectilinear -r
	
	Path of the created rectilinear image file.

Created rectilinear image parameters :

	--width -w, --height -t
	
	Width and height, in pixels, of the rectilinear image.

Gnomonic projection parameters :

	--nadir-horizontal -u, --nadir-vertical -v
	
	Horizontal and vertical angles, in degrees, of the center of the
	rectilinear image. Considering the standard equirectangular angle
	definition, the horizontal origin correspond to the left edge of 
	the equirectangular mapping.

	--apperture-horizontal -a, --apperture-vertical -b
	
	Half horizontal and vertical appertures, in degrees, of the gnomonic 
	projection. 

Interpolation method parameter :

	--interpolation -i
	
	Interpolation method : bilinear, bicubic, bipentic or biheptic.

Help parameter : 

	--help -h

	Display minimal usage summary.

The software execution speed depends mostly on the size of the created image and the selected interpolation method.

## Demonstration

The software results are illustrated using the following equirectangular mapping of a panorama taken with an [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) camera [_(copyright (c) Didier Mouron under CC BY-SA license)_](http://totm.ch/) : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_2/norama-eqr2gnomo/equirectangular.jpg?raw=true"height="256" width="512"> 
</p>

Considering specific angular and apparture parameters, a rectilinear mapping is extracted through gnomonic reprojection :

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_2/norama-eqr2gnomo/rectilinear.jpg?raw=true"height="256" width="256"> 
</p>

Any kind of angular parameters, in the defined ranges, can be used to extract rectilinear mapping.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

	$ make clean && make

The binary is placed in the local bin directory and is not copied in the norama-suite main bin directory. To generate the documentation, use the command : 

	$ make documentation

When documentation is generated, the previous one is preliminary removed.