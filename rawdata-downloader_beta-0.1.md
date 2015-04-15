## Overview

This software must be installed by the superuser on the machine where you connect the eSATA cables.

This software is primarily intended to download data from [Elphel PHG cameras](http://www.elphel.com) equipped with single or multiple eSATA multiplexers. 

Secondarily its components allow you to run a script for all the specified camera modules (with process-modules), eg for reformatting the camera disks (see below); or to request a specific disk to be activated by the multiplexer (see below).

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

  SYNOPSIS:

       connect-module [OPTION ...] <camera_module_index>

  DESCRIPTION: 
  
       Request the Eysesis4PI esata multiplexer to activate the SSD related to
       the specified camera module index, and return the device path.

  OPTIONS SUMMARY:

       -h|--help                   display this
       -v|--verbose                verbose output
       -d|--debug                  enable debugging mode
       -m|--mountpoint <path>      parent location of the 'camera' directory
       -I|--baseip <base_ip>       base ip, defaults to 192.168.0
       -i|--masterip <master_ip>   master camera ip, defaults to 221
       -n|--nochecklist            dont check camera uptime first
       <camera_module_index>       the camera module index wanted


## Usage

The _rawdata-downloader_ script expect the following parameters : 

    <mount_point>

    specifying the parent directory of the "camera" folder.

Default values can be modified by editing /etc/defaults/rawdata-downloader.

## Demonstration

Before running rawdata-downloader for the first time for a given camera unit, you must run "build-modules-file" on the machine where the eSATA cables are connected:

    # build-modules-list -m <mount_point>

This will create a file named _&lt;mount_point>/camera/&lt;mac_address>/rawdata-downloader/modules_ with the table allowing to match the _camera modules_ indexes with the _multiplexer / ssd_ index pairs and _ssd_ serial numbers.

Usage : 

    # rawdata-downloader <mount_point>

On success, this will copy the modules content to a set of directories named &lt;mount_point>/rawdata/</_&lt;mac_address>/master/&lt;master_timestamp>/mov/&lt;module_index>/_ 

Then the script will return &lt;_mac_address_> &lt;_master_timestamp_> on stdout.

When successful backup is confirmed, you can format the camera hard disks with:
 
    # process-modules -a format-module


## Build the project

The scripts can be moved to the ./bin directory with :

    $ make clean && make

On the machine where you connect the eSATA cables, you must install the udev related files at the system level with : 
  
    # make install-system-tools