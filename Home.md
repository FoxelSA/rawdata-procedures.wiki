## Overview - rawdata-procedures beta

The _rawdata-procedures_ scripts suite is dedicated to camera raw data processing. It allows to perform the necessary steps to download and prepare camera incomming data for more advenced processing. It includes raw data downloads from the device, the initial segmentation based on device logs and data preprocessing such as image extraction.

## Presentation

The _rawdata-procedures_ is currently in beta 1.0 (master). Documentation will be accessible with release 1.0 (v1.0) scheduled on November 21, 2014. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Compilation

To clone the repository, use the command : 

    $ git clone https://github.com/FoxelSA/rawdata-procedures.git
    $ cd rawdata-procedures

To build the binaries directory using make, use the command : 

    $ make clean && make

To install or uninstall the binaries on the local computer, use the command : 

    # make install
    # make uninstall
