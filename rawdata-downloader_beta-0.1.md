## Overview

This software is intended to download data from [Elphel PHG cameras](http://www.elphel.com) equipped with single or multiple eSATA multiplexers.

It is made in two parts:

1. __rawdata-download__ is the script that actually performs the copy, with the help of an udev rule to handle hot-swapping. It must be installed by the superuser on the machine where you connect the eSATA cables.

2. __rawdata-downloader__ (run in the context of the rawdata-procedures super-script) will run the rawdata-download script, move the rsync-ed files to their respective destinations, and set the target directories permissions. On success, the MAC address from the master camera and the oldest timestamp transferred will be returned on stdout. rawdata-downloader must be run by the superuser.

## Usage

The _rawdata-downloader_ script expect the following parameters : 

    nothing (no argument script)

    This allows to specify the camera directory mount point of the standard
    data directory structure on the local computer.

## Demonstration

he standard usage of the script is illustrated as follows : 

    rawdata-downloader /some/path/

where the given path points the camera directory of the standard directory structure.

## Compilation

The scripts can be moved to binaries directory using its specific makefile by simply typing in its base directory :

	make clean && make all

The scripts are placed in the local bin directory and is not copied in the rawdata-procedures main bin directory.





## Installation

On the machine where you connect the eSATA cables, you must install rawdata-download and the udev rule at the system level with: 
  
        sudo make install-system-tools

The rawdata-downlader script can be copied from the src/bin to the ./bin directory with :

        make install

## Prerequisite

Before running rawdata-downloader for the first time for a given camera unit, you must run "build-modules-list" on the machine where the eSATA cables are connected:

        build-modules-list <destination_path>

This will create in the destination directory, a file named _&lt;mac_address>/info/rawdata-downloader/modules_ with a table allowing to match the _camera modules_ indexes with the _multiplexer / ssd_ index pairs and _ssd_ serial numbers.

## Usage

        rawdata-downloader <destination_path>

On success, this will create in the destination directory, a set of folders named _&lt;mac_address>/raw/sync/&lt;oldest_timestamp>/{0,...}_ that will receive the remote ssd contents.

Then the script will return on stdout the &lt;_mac_address_> from the master camera along with the &lt;_oldest_timestamp_transferred_>.

## Configuration

Default values can be modified by editing /etc/defaults/rawdata-downloader