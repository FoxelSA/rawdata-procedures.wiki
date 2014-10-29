## Overview

The _rawdata-jp4trasher_ script is used to edit rawdata-navigator.json produced by csps and flag timestamps as 'trashed' or 'validated' if all jp4 modules are present based on the relation table produced by _rawdata-jp4table_

## Usage

    Usage: ./rawdata-jp4trasher [OPTIONS]

    [Required arguments]
    -d --mount-point        Base mount directory
    -m --mac-address        Camera MAC address
    -t --master-timestamp   Master timestamp

    [Optional arguments]
    -o --output             Show STDOUT logs
    -h --help               Show this message

## Demonstration

    rawdata-jp4trasher --mount-point MOUNT --mac-address MAC \ 
    --master-timestamp TIMESTAMP_M

## Compilation

The scripts can be moved to binaries directory using its specific makefile by simply typing in its base directory :

	make clean && make all

The scripts are placed in the local bin directory and is not copied in the rawdata-procedures main bin directory.