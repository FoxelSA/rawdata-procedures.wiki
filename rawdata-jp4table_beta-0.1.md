## Overview

The _rawdata-jp4table_ script is used to create a relation table between JP4 files and MOV files to determine which MOV contains specified JP4 files 

## Usage

The _rawdata-jp4table_ script expect the following parameters : 

    --mount-point       

    This allows to specify the mount point of the standard data directory
    structure on the local computer.

    --mac-address

    This argument allows to specify the camera MAC address.

    --master-timestamp -t

    This argument allows to specify the master allocation timestamp.

    --disk-threads

    Use GNU parallel with specified number of threads (one MOV per thread).

    --output -o

    Shows STDOUT logs.

    --help -h               

    Shows script help.

## Demonstration

The standard usage of the script is illustrated as follows : 

    $ rawdata-jp4table --mount-point /some/path/ \
                       --mac-address AA:BB:CC:DD:EE:FF \ 
                       --master-timestamp 1400686704

## Compilation

The scripts can be moved to binaries directory using its specific makefile by simply typing in its base directory :

    $ make clean && make

The scripts are placed in the local bin directory and is not copied in the rawdata-procedures main bin directory.