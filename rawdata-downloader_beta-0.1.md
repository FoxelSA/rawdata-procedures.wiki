## Overview

The _rawdata-downloader_ script is used to download raw data from cameras.

## Usage

The _rawdata-downloader_ script expect the following parameters : 

    --mount-point       

    This allows to specify the mount point of the standard data directory
    structure on the local computer.
    
    [Optional arguments]

    --verify

    Verify if all files from camera are properly downloaded

    --format

    Just format camera (implies --verify before)

    --format-after-download

    Format camera after download (implies --verify before)

    --force-format

    Format camera without verification [DANGEROUS]

    --help               

    Shows script help.

## Demonstration

The standard usage of the script is illustrated as follows : 

    $ rawdata-downloader --mount-point /some/path/

## Compilation

The scripts can be moved to binaries directory using its specific makefile by simply typing in its base directory :

    $ make clean && make

The scripts are placed in the local bin directory and is not copied in the rawdata-procedures main bin directory.