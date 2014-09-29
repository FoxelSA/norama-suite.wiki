## Overview - Beta 0.2

The _norama-rotate_ tool is used to apply a rotation transformation to the panoramic sphere represented by the equirectangular mapping. In some cases, the panoramic camera is not used horizontally. The consequence for panoramas viewer is that the natural horizon of the scene is different of the horizon of the mapping, and so, of the viewer itself. This tool is able to counterbalance this effect through rotation transform.

The applied rotation transform brings the original panorama on the rotated one using the following expression : considering the three rotation matrices associated to the basic vectors, the rotation transform is given by : 

	R(x,y,z) = R_z(z) R_y(y) R_x(x)

The **x** and **y** basis vectors are coplanar with the equirectangular horizon plane of the original mapping and **x** is pointing toward the equirectangle mapping left edge, when the **y** one point the last quarter of the mapping.

## Usage

The _norama-rotate_ tool expect the following parameters that have each a default value. Starting with the stream parameters : 

	--input -n

	Path of the equirectangular input image file.

	--output -o

	Path of the equirectangular output image file.

Rotation parameters : 

	--angle-x -x, --angle-y -y, --angle-z -z

	Angles, in degrees, that define the rotation matrix.

Interpolation method parameter :

	--interpolation -i
	
	Interpolation method : bilinear, bicubic, bipentic or biheptic.

Help parameter : 

	--help -h

	Display minimal usage summary.

The software execution speed depends mostly on the size of the equirectangular mapping and the selected interpolation method.

## Demonstration

The software results are illustrated using the following equirectangular mapping of a panorama taken with the [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) near the summit of the Jungfrau in Switzerland : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_2/norama-rotate/jungfrau-raw.jpg?raw=true"height="256" width="512"> 
</p>

Two angles are used to bring the scene horizon back on the horizon of the equirectangular mapping. The resulting equirectangular image is given below : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_2/norama-rotate/jungfrau-rotated.jpg?raw=true"height="256" width="512"> 
</p>

Rotation transform on panoramas can also be used in other contexts, where an arbitrary rotation is required.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

	make clean && make all

The binary is placed in the local bin directory and is not copied in the norama-suite main bin directory. To generate the documentation, use the command : 

	make documentation

When documentation is generated, the previous one is preliminary removed.