## Overview - Beta 0.2

The _norama-rotate_ tool is used to apply a rotation transform to the panoramic sphere represented by the equirectangular mapping. This operation is typically used to align the mapping to a specific frame such as local earth frame.

The rotation is performed according to _libgnomonic_ frame. The three angles rotation matrix is computed in the following way : 

    R(azimuth,elevation,roll) = R_y(elevation) R_z(azimuth) R_x(roll)

The mapped sphere is virtually left unchanged and the rotated mapping is interpreted as the equirectangular output image.

## Usage

The _norama-rotate_ software expects the following arguments and parameters. Starting with the stream arguments and parameters : 

    --input -i

    Path of the equirectangular input image file.

    --output -o

    Path of the equirectangular output image file.

Rotation arguments and parameters : 

    --azimuth -a, --elevation -e, --roll -r

    Angles, in degrees, that define the rotation matrix.

Interpolation method arguments and parameters :

    --interpolation -n
	
    Interpolation method : bilinearf, bicubicf, bipenticf or bihepticf.

The parallelization arguments and parameters are : 

    --threads -t

    This parameter is used to override the default thread count for
    performence improvement.

Finally, the help switch is : 

    --help -h

    Display minimal usage summary.

The software execution speed depends mostly on the size of the equirectangular mapping and the selected interpolation method.

## Demonstration

The software results are illustrated using the following equirectangular mapping of a panorama taken with an [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) near the summit of the Jungfrau in Switzerland : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_2/norama-rotate/jungfrau-raw.jpg?raw=true" height="256" width="512"> 
</p>

Two angles are used to bring the scene horizon back on the horizon of the equirectangular mapping, an _elevation_ angle of _18_ degrees and a _roll_ angle of _2_ degrees. The obtained equirectangular mapping image is given below : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_2/norama-rotate/jungfrau-rotated.jpg?raw=true" height="256" width="512"> 
</p>

Rotation transform on equirectangular mappings can also be used in other contexts, where an arbitrary rotation is required.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

	$ make clean && make

The binary is placed in the local bin directory and is not copied in the norama-suite main bin directory. To generate the documentation, use the command : 

	$ make documentation

When documentation is generated, the previous one is preliminary removed.