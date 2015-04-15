## Overview

This software must be installed by the superuser on the machine where you connect the eSATA cables.

This software is primarily intended to download data from [Elphel PHG cameras](http://www.elphel.com) equipped with single or multiple eSATA multiplexers. 

Secondarily its components allow you to run a script for all the specified camera modules (with process-modules), eg for reformatting the camera disks with "process-modules --all format-module"; or to request a specific disk to be activated by the multiplexer (with "connect-module <module_index>").

1. __build-modules-file__ must be run once for every new camera, to build the table of correspondences between modules, multiplexers, multiplexer disk indexes and hard disk serial numbers (used by command "connect-module" described below), with the help of an udev rule to handle hot-swapping.

      SYNOPSIS: 
           
        build-modules-file [OPTION ...]
         
      DESCRIPTION:  
           
        Source the specified script for every Eyesis4PI module specified
           
      OPTIONS SUMMARY:     
           
        -h|--help                   display this
        -v|--verbose                verbose output
        -m|--mountpoint <path>      parent location of the 'camera' directory
        -I|--baseip <base_ip>       base ip, defaults to 192.168.0
        -i|--masterip <master_ip>   master camera ip, defaults to 221
        -d|--debug                  debug mode
        -p|--proc                   hotswap using proc
    
2. __rawdata-downloader__ (run in the context of the rawdata-procedures super-script) will run the "backup-module" script using the "process-modules" command, and set the target directories permissions. On success, the MAC address from the master camera and the master timestamp will be returned on stdout.
3. __process-modules__ This command will run the specified script for every Eyesis4PI module specified. This is the script that actually performs the rsync when given "backup-module" as parameter, and that allows you to reformat the disks when given "format-module" as parameter.

    SYNOPSIS:

        process-modules [OPTION ...] <script> [ -a|--all | <module_index> ...]"
    
    DESCRIPTION: 
      
        Source the specified script for every Eyesis4PI module specified

    OPTIONS SUMMARY:
    
        -h|--help                   display this
        -v|--verbose                verbose output
        -m|--mountpoint <path>      parent location of the 'camera' directory
        -I|--baseip <base_ip>       base ip, defaults to 192.168.0
        -i|--masterip <master_ip>   master camera ip, defaults to 221
        -a|--all                    process all modules
        -d|--debug                  debug mode
        <script>                    script to be sourced
        <module_index>              camera module index (mutually exclusive with option -a)
    

4. __connect-module__ ask the multiplexer to activate the eSATA connection for the specified module hard disk, with the help of an udev rule to handle hot-swapping,  using data previously collected by command "build-modules-file" (which is must be run once for all for each new camera)



## Usage

The _rawdata-downloader_ script expect the following parameters : 

    nothing (no argument script)

    This allows to specify the camera directory mount point of the standard
    data directory structure on the local computer.

Default values can be modified by editing /etc/defaults/rawdata-downloader.

## Demonstration

Before running rawdata-downloader for the first time for a given camera unit, you must run "build-modules-file" on the machine where the eSATA cables are connected:

    # build-modules-list -m <mount_point>

This will create in the destination directory, a file named _&lt;mac_address>/rawdata-downloader/modules_ with a table allowing to match the _camera modules_ indexes with the _multiplexer / ssd_ index pairs and _ssd_ serial numbers.

The standard usage of the script is illustrated as follows : 

    # rawdata-downloader <mount_point>

where <mount_point> is the directory containing the camera directory of the standard directory structure. On success, this will create in the destination directory, a set of folders named _&lt;mac_address>/raw/sync/&lt;oldest_timestamp>/_ that will receive the remote ssd contents.

Then the script will return on stdout the &lt;_mac_address_> from the master camera along with the &lt;_master_timestamp_>.

## Compilation

The scripts can be moved to binaries directory using its specific makefile by simply typing in its base directory :

    $ make clean && make

The scripts are placed in the local bin directory and is not copied in the rawdata-procedures main bin directory.

On the machine where you connect the eSATA cables, you must install the udev related files at the system level with : 
  
    # make install-system-tools