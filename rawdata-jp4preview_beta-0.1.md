## Overview

The _rawdata-jp4preview_ script is used to create preview panoramas

## Usage

    Usage: ./rawdata-jp4preview [OPTIONS]

    [Required arguments]
    -d --mount-point        Base mount directory
    -m --mac-address        Camera MAC address
    -t --master-timestamp   Master timestamp

    [Optional arguments]
    -h --help               Prints this
    -s --segment-timestamp  Segment timestamp
    -j --threads            Use GNU parallel with x threads
    -n --no-split           Exit program
    -b --no-debayer         Write grayscale images (without debayer)

## Demonstration

The standard usage of the script is illustrated as follows : 

    rawdata-jp4preview --mount-point MOUNT --mac-address MAC \ 
    --master-timestamp TIMESTAMP_M

## Dependencies

Open a terminal and execute the following commands to install required dependencies

    sudo apt-get install imagemagick libjpeg-turbo-progs dcraw

Also, follow this page to install movie2dng

[http://wiki.elphel.com/index.php?title=Movie2dng](http://wiki.elphel.com/index.php?title=Movie2dng)

## Compilation

The scripts can be moved to binaries directory using its specific makefile by simply typing in its base directory :

	make clean && make all

The scripts are placed in the local bin directory and is not copied in the rawdata-procedures main bin directory.