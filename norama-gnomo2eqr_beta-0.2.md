## Overview - Beta 0.2

The _norama-gnomo2eqr_ software invert the transformation performed by norama-eqr2gnomo. It takes an entire equirectangular mapping and reproject the content of the rectilinear mapping back into the panorama. It provides a way of editing panoramas without having to deal with the equirectangular mapping distortions.

A grayscale image, containing the rectilinear alpha channel, is used to perform the inverted gnomonic projection. This mask has to be the same size as the rectilinear image.

## Usage

The _norama-gnomo2eqr_ expect the following parameters that have each a default value. Starting with the stream parameters :

	--equirectangular -e
	
	Path of the equirectangular input image file.

	--mask -m

	Path of the rectilinear grayscale input image containing the
	rectilinear alpha channel.

	--rectilinear -r
	
	Path of the rectilinear input image file.

	--output -o

	Path for the equirectangular output image file.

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

The software execution speed depends mostly on the size of the images and the selected interpolation method.

## Demonstration

Considering the following equirectangular mapping of a panorama taken with an [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) camera [_(copyright (c) Didier Mouron under CC BY-SA license)_](http://totm.ch/) : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/img/norama-gnomo2eqr/equirectangular.jpg?raw=true"height="256" width="512"> 
</p>

the following edited rectilinear image (left) and its alpha channel (right) stored in a grayscale image : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/img/norama-gnomo2eqr/rectilinear-edited.jpg?raw=true"height="256" width="256">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/img/norama-gnomo2eqr/rectilinear-mask.jpg?raw=true"height="256" width="256"> 
</p>

and its alpha channel stored in the following grayscale image : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/img/norama-gnomo2eqr/rectilinear-mask.jpg?raw=true"height="256" width="256"> 
</p>

the following result is obtained using norama-gnomo2eqr : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/img/norama-gnomo2eqr/equirectangular-corr.jpg?raw=true"height="256" width="512"> 
</p>

One understand easely that the gnomonic projection parameters have to be same as the parameters used to extract the rectilinear image.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

	make clean && make all

The binary is placed in the local bin directory and is not copied in the norama-suite main bin directory. To generate the documentation, use the command : 

	make documentation

When documentation is generated, the previous one is preliminary removed.