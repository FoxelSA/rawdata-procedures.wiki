## Overview

The _rawdata-jp4preview_ script is used to create preview panoramas

## Usage

The _rawdata-jp4preview_ script expect the following parameters : 

    --mount-point/-d       

    This allows to specify the mount point of the standard data directory
    structure on the local computer.

    --mac-address/-m

    This argument allows to specify the camera MAC address.

    --master-timestamp/-t

    This argument allows to specify the master allocation timestamp.

    --segment-timestamp/-s

    This argument allows to specify the segment allocation timestamp.

    --no-debayer/-b (switch)

    This switch ask for gray-scale previews of jp4 images.

    --no-split/-n (switch)

    Exit the script.

    --threads

    Use GNU parallel with specified number of threads.

    --help/-h               

    Shows script help.

## Demonstration

The standard usage of the script is illustrated as follows : 

    rawdata-jp4preview --mount-point /some/path/ \
                       --mac-address AA:BB:CC:DD:EE:FF \ 
                       --master-timestamp 1400686704

## Dependencies

Open a terminal and execute the following commands to install required dependencies

    sudo apt-get install imagemagick libjpeg-turbo-progs dcraw

Also, follow this page to install movie2dng

[http://wiki.elphel.com/index.php?title=Movie2dng](http://wiki.elphel.com/index.php?title=Movie2dng)

## Compilation

The scripts can be moved to binaries directory using its specific makefile by simply typing in its base directory :

	make clean && make all

The scripts are placed in the local bin directory and is not copied in the rawdata-procedures main bin directory.