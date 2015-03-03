## Overview

The _rawdata-dbpusher_ script is used to push segments/poses into a MySQL database

## Usage

The _rawdata-dbpusher_ script expect the following parameters : 

    --mount-point       

    This allows to specify the mount point of the standard data directory
    structure on the local computer.

    --mac-address

    This argument allows to specify the camera MAC address.

    --master-timestamp

    This argument allows to specify the master allocation timestamp.

    --segment-timestamp

    This argument allows to specify the segment allocation timestamp.

    --update-split-flag

    Update split flag in database.

    --update-preview-flag

    Update preview flag in database.

    --update-corrupted

    Update corrupted images raw status in database

    --help             

    Shows script help.

## Demonstration

The standard usage of the script is illustrated as follows : 

    $ rawdata-dbpusher --mount-point /some/path/ \
                       --mac-address AA:BB:CC:DD:EE:FF \ 
                       --master-timestamp 1400686704

## Compilation

The scripts can be moved to binaries directory using its specific makefile by simply typing in its base directory :

    $ make clean && make

The scripts are placed in the local bin directory and is not copied in the rawdata-procedures main bin directory.