## Overview - rawdata-procedures (alpha)

The _rawdata-procedures_ scripts suite is dedicated to camera raw data processing. It allows to perform the necessary steps to download and prepare camera incomming data for more advenced processing. It includes raw data downloads from the device, the initial segmentation based on device logs and data preprocessing such as image extraction.

## Presentation

The _rawdata-procedures_ is currently in alpha (master). Documentation will be accessible with release 0.1 (v0.1) scheduled on November 7th 2014. The beta 0.1 (master) is scheduled on October 30th 2014. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Development

The _rawdata-procedures_ is currently in alpha (master). The master branch contains the alpha version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

The _rawdata-procedures_ comes with the following dependencies and has been developed under Ubuntu 14.04 : 

* __GNU Bash__ <[Bash website](https://www.gnu.org/software/bash/bash.html)>

* __Linux Kernel__ <[Linux kernel website](https://www.kernel.org/)>

* __udev__ <[]()>
* fsck.ext2
* rsync
* inotifywait
* arp
* wget
* ssh
* [sshall](https://github.com/luxigo/sshall) 

* __Python__ <[Python website](https://www.python.org/)>

* __ExifRead__ <[ExifRead website](https://pypi.python.org/pypi/ExifRead)>

* __csps-suite alpha (master@niam-foxel)__ <[github repository](https://github.com/niam-foxel/csps-suite)>

## Compilation

To clone the repository, use the command : 

    $ git clone git@github.com:FoxelSA/rawdata-procedures.git
    $ cd rawdata-procedures

To build the binaries directory using make, use the command : 

    $ make clean && make all

To install or uninstall the binaries on the local computer, use the command : 

    # make install
    # make uninstall
