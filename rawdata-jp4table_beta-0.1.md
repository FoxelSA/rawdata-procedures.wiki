## Overview

The _rawdata-jp4table_ script is used to create a relation table between JP4 files and MOV files to determine which MOV contains specified JP4 files 

## Usage

The _rawdata-jp4table_ script expect the following parameters : 

    --mount-point/-d       

    This allows to specify the mount point of the standard data directory
    structure on the local computer.

    --mac-address/-m

    This argument allows to specify the camera MAC address.

    --master-timestamp/-t

    This argument allows to specify the master allocation timestamp.

    --threads/-j

    Use GNU parallel with specified number of threads.

    --output/-o

    Shows STDOUT logs.

    --help/-h               

    Shows script help.

## Demonstration

    rawdata-jp4table --mount-point MOUNT --mac-address MAC \ 
    --master-timestamp TIMESTAMP_M

## Dependencies

Open a terminal and execute the following commands to install required dependencies

    sudo apt-get install python-pip
    sudo pip install exifread

## Compilation

The scripts can be moved to binaries directory using its specific makefile by simply typing in its base directory :

	make clean && make all

The scripts are placed in the local bin directory and is not copied in the rawdata-procedures main bin directory.