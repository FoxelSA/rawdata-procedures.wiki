## Overview

The _rawdata-jp4trasher_ script is used to edit rawdata-navigator.json produced by csps and flag timestamps as 'trashed' or 'validated' if all jp4 modules are present based on the relation table produced by _rawdata-jp4table_

## Usage

The _rawdata-jp4trasher_ script expect the following parameters : 

    --mount-point/-d       

    This allows to specify the mount point of the standard data directory
    structure on the local computer.

    --mac-address/-m

    This argument allows to specify the camera MAC address.

    --master-timestamp/-t

    This argument allows to specify the master allocation timestamp.

    --output/-o

    Show STDOUT logs.

    --help/-h               

    Shows script help.

## Demonstration

    rawdata-jp4trasher --mount-point MOUNT --mac-address MAC \ 
    --master-timestamp TIMESTAMP_M

## Compilation

The scripts can be moved to binaries directory using its specific makefile by simply typing in its base directory :

	make clean && make all

The scripts are placed in the local bin directory and is not copied in the rawdata-procedures main bin directory.