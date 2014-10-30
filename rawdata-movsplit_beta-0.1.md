## Overview

The _rawdata-movsplit_ script is used to split MOV files into JP4 files

## Usage

The _rawdata-movsplit_ script expect the following parameters : 

    --mount-point/-d       

    This allows to specify the mount point of the standard data directory
    structure on the local computer.

    --mac-address/-m

    This argument allows to specify the camera MAC address.

    --master-timestamp/-t

    This argument allows to specify the master allocation timestamp.

    --segment-timestamp/-s

    This argument allows to specify the segment allocation timestamp.

    --threads

    Use GNU parallel with specified number of threads.

    --no-split/-n (switch)

    Exit the script.

    --output/-o

    Show STDOUT logs.

    --help/-h               

    Shows script help.

## Demonstration


The standard usage of the script is illustrated as follows : 

    rawdata-movsplit --mount-point /some/path/ \
                     --mac-address AA:BB:CC:DD:EE:FF \ 
                     --master-timestamp 1400686704

## Dependencies

Open a terminal and execute the following commands to install required dependencies

    sudo apt-get install python-pip
    sudo pip install exifread

## Compilation

The scripts can be moved to binaries directory using its specific makefile by simply typing in its base directory :

	make clean && make all

The scripts are placed in the local bin directory and is not copied in the rawdata-procedures main bin directory.