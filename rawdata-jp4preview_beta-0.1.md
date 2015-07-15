## Overview

The _rawdata-jp4preview_ script is used to create preview panoramas

## Usage

The _rawdata-jp4preview_ script expect the following parameters : 

    --mount-point    

    This allows to specify the mount point of the standard data directory
    structure on the local computer.

    --mac-address

    This argument allows to specify the camera MAC address.

    --master-timestamp

    This argument allows to specify the master allocation timestamp.

    --segment-timestamp

    This argument allows to specify the segment allocation timestamp.

    --no-split (switch)

    Exit the script.

    --no-debayer (switch)

    This switch ask for gray-scale previews of jp4 images.

    --write-tiles

    Write full resolution sensor tiles

    --full-previews

     Write full resolution previews and 4K videos

    --force
    
    Bypass preview flag in JSON

    --cpu-threads

    Use GNU parallel with specified number of threads (one panorama per thread).

    --help              

    Shows script help.

## Demonstration

The standard usage of the script is illustrated as follows : 

    $ rawdata-jp4preview --mount-point /some/path/ \
                         --mac-address AA:BB:CC:DD:EE:FF \ 
                         --master-timestamp 1400686704

## Compilation

The scripts can be moved to binaries directory using its specific makefile by simply typing in its base directory :

    $ make clean && make

The scripts are placed in the local bin directory and is not copied in the rawdata-procedures main bin directory.