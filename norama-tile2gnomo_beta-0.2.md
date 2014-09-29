## Overview - Beta 0.2

The _norama-tile2gnomo_ software performs a gnomonic projection based on a tile of an entire equirectangular mapping. This software is specific to the [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) camera and moreover on the data processing of the camera images.

Considering the Eyesis4Pi data processing, the raw images coming from the sensors are heavily treated in term of chromatic aberrations and lense distortions. As a result, equirectangular tiles are provided by the process. This algorithm is set to retrieve the original sensor image from the tile, keeping all the performed correction. 

## Usage

The _norama-tile2gnomo_ software expect the following parameters that have each a default value. Starting with the stream parameters :

	--equirectangular -e

	Path to the input equirectangular tile image.

	--rectilinear -r

	Path to the output rectilinear image.

Projection parameters : 

	--width -w, --height -t

	Size, in pixels, of the desired rectilinear image.

	--full-width -f, --full-height -g

	Size, in pixels, of the entire equirectangular mapping.

	--eqr-position-x -x, --eqr-position-y -y

	Position, in pixels, of the top-left corner of the equirectangular 
	tile in the entire mapping.

	--eqr-center-x -c, --eqr-center-y -d

	Position, in pixels, of the center of the gnomonic projection in the
	tile coordinates system. Floating point value can be given.

Interpolation method parameter :

	--interpolation -i
	
	Interpolation method : bilinear, bicubic, bipentic or beheptic.

Help parameter : 

	--help -h

	Display minimal usage summary.

The software execution speed depends mostly on images size and the selected interpolation method.

## Demonstration

Considering the following equirectangular mapping of a panorama taken with an Eyesis4Pi camera near the summit of the Jungfrau in Switzerland : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_1/norama-tile2gnomo/panorama.jpg?raw=true"height="256" width="512"> 
</p>

and the following equirectangular tile extracted from the panorama : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_1/norama-tile2gnomo/tile.jpg?raw=true"height="256" width="256"> 
</p>

the result of the gnomonic projection performed on the based of the tile itself is given by : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_1/norama-tile2gnomo/gnomonic.jpg?raw=true"height="256" width="256"> 
</p>

As said befor, the process is specific to the Eyesis4Pi camera data processing and should not be considered as a general projection algorithm.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

	make clean && make all

The binary is placed in the local bin directory and is not copied in the norama-suite main bin directory. To generate the documentation, use the command : 

	make documentation

When documentation is generated, the previous one is preliminary removed.