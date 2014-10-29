## Overview

The _rawdata-jp4table_ script is used to create a relation table between JP4 files and MOV files to determine which MOV contains specified JP4 files 

## Usage

    Usage: ./rawdata-jp4table [OPTIONS]

    [Required arguments]
    -d --mount-point        Base mount directory
    -m --mac-address        Camera MAC address
    -t --master-timestamp   Master timestamp

    [Optional arguments]
    -j --threads            Jobs count (Threads)
    -o --output             Show STDOUT logs
    -h --help               Show this message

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