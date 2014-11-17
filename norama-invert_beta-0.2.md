## Overview

The _norama-invert_ software offers the possibility to perform invert operation of every projection implemented in the _norama-direct_ software. As a result, it usage is stricly the same as the _norama-direct_ software except that input and output role of the image is reverted.

## Usage

## Demonstration

For the demonstration, we consider the following equirectangular mapping [_(copyright (c) Didier Mouron under CC BY-SA license)_](http://totm.ch/) captured using an [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) camera : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_2/norama-invert/equirectangular.jpg?raw=true" width="512"> 
</p>

The goal is here to use both _norama-direct_ and _norama-invert_ software to perform a correction of the mapping in the area where mapping distortions are the worst. The idea is to remove the tripod of the camera. The following rectilinear image is then computed with an _elevation_ angle of minus _90_ degrees : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_2/norama-invert/rectilinear.jpg?raw=true" width="256"> 
</p>

The tripod removal is performed on the rectilinear image that cancel the distortion of the entire mapping as illustrated on the following image : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_2/norama-invert/rectilinear-edit.jpg?raw=true" width="256"> 
</p>

Using the _norama-invert_ software, the edited rectilinear image is considered as input image and is drawn back in the original mapping : 

<p align="center">
<img src="https://github.com/FoxelSA/norama-suite/blob/master/doc/image/release-v0_2/norama-invert/equirectangular-edit.jpg?raw=true" width="512"> 
</p>

For this last operation, the original equirectangular mapping is considered as output image seed. As a result, it is not necessary to provide the output image resolution, implicitely given by the seed image. Moreover, the invert projection parameters are the strict same as the parameters used for rectilinear image computation.