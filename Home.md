## Overview - rawdata-procedures (alpha)

The rawdata-procedures scripts suite is dedicated to camera raw data processing. It allows to perform the necessary steps to download and prepare camera incomming data for more advenced processing. It includes raw data downloads from the device, the initial segmentation based on device logs and data preprocessing such as image extraction.

## Presentation

The rawdata-procedures is currently in alpha (master). Documentation will be accessible with release 0.1 (v0.1) scheduled on November 7th 2014. The beta 0.1 (master) is scheduled on october 30th 2014. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Development

The rawdata-procedures is currently in alpha (master). The master branch contains the alpha version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

The libcsps comes with the following dependencies : 

* __libinter 0.2 (v0.2)__ <[github repository](https://github.com/FoxelSA/libinter/tree/v0.2)> (provided as sub-module)

Documentation is build using doxygen : 

* __doxygen__ <[doxygen website](http://www.stack.nl/~dimitri/doxygen/)>

## Compilation

To clone the repository, use the command : 

    git clone git@github.com:FoxelSA/libcsps.git --recursive
    cd libcsps
    git checkout v0.1

To build the binaries using make, use the command : 

    make clean && make all

To generate the documentation, use the command : 

    make documentation

When documentation is generated, the previous one is preliminary removed.
