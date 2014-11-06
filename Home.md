## Overview - rawdata-procedures beta 0.1 (master)

The _rawdata-procedures_ scripts suite is dedicated to camera raw data processing. It allows to perform the necessary steps to download and prepare camera incomming data for more advenced processing. It includes raw data downloads from the device, the initial segmentation based on device logs and data preprocessing such as image extraction.

## Presentation

The _rawdata-procedures_ is currently in beta 0.1 (master). Documentation will be accessible with release 0.1 (v0.1) scheduled on 7th November 2014.

## Development

The _rawdata-procedures_ is currently in beta 0.1 (master). The master branch contains the beta 0.1 version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

The _rawdata-procedures_ has been validated for Ubuntu 14.04 LTS and comes with the following package dependencies : 

* __build-essential__
* __inotify-tools__
* __rsync__
* __python (2.7.6)__
* __python-pip__
* __imagemagick__
* __libjpeg-turbo-progs__ 
* __dcraw__
* __parallel__
* __mencoder__

Finish the package installation executing the command : 

    # pip install exifread

The _rawdata-procedures_ comes with the following external dependencies : 

* __movie2dng (master)__ <[github repository](https://github.com/luxigo/Movie2DNG)>
* __pycheckjpeg (master)__ <[github repository](https://github.com/F0x06/pycheckjpeg)>
* __sshall (master)__ <[github repository](https://github.com/luxigo/sshall)>
* __csps-suite alpha (master)__ <[github repository](https://github.com/niam-foxel/csps-suite)>

Follow the compilation and installation procedures provided by each external dependency.

## Compilation

To clone the repository, use the command : 

    $ git clone https://github.com/FoxelSA/rawdata-procedures.git
    $ cd rawdata-procedures

To build the binaries directory using make, use the command : 

    $ make clean && make

To install or uninstall the binaries on the local computer, use the command : 

    # make install
    # make uninstall
