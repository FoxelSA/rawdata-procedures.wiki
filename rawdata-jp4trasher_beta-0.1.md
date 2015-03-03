## Overview

The _rawdata-jp4trasher_ script is used to edit rawdata-navigator.json produced by csps and flag timestamps as 'trashed' or 'validated' if all jp4 modules are present based on the relation table produced by _rawdata-jp4table_

## Usage

The _rawdata-jp4trasher_ script expect the following parameters : 

    --mount-point       

    This allows to specify the mount point of the standard data directory
    structure on the local computer.

    --mac-address

    This argument allows to specify the camera MAC address.

    --master-timestamp

    This argument allows to specify the master allocation timestamp.

    --output -o

    Show STDOUT logs.

    --auto-segmented (switch) 

    Exit if not specified.

    --help -h               

    Shows script help.

## Demonstration

The standard usage of the script is illustrated as follows : 

    $ rawdata-jp4trasher --mount-point /some/path/ \
                         --mac-address AA:BB:CC:DD:EE:FF \ 
                         --master-timestamp 1400686704

## Compilation

The scripts can be moved to binaries directory using its specific makefile by simply typing in its base directory :

    $ make clean && make

The scripts are placed in the local bin directory and is not copied in the rawdata-procedures main bin directory.