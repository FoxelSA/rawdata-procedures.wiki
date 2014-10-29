## Overview

This software is intended to download data from [Elphel PHG cameras](http://www.elphel.com) equipped with single or multiple eSATA multiplexers.

It is made in two parts:

1. **rawdata-download** is the script that actually performs the copy, with the help of an udev rule to handle hot-swapping. It must be installed by the superuser on the machine where you connect the eSATA cables .

2. **rawdata-downloader** (run in the context of the rawdata-procedures superscript) will run the rawdata-download script, move the rsync-ed files to their respective destinations, and set the target directories permissions. On success, the mac address from the master camera and the oldest timestamp transferred will be returned on stdout. rawdata-downloader must be run by the superuser.

## Dependencies

On the machine where you connect the eSATA cables, you must resolve the following dependencies:
* udev
* fsck.ext2
* rsync
* inotifywait
* arp
* wget
* ssh
* [sshall](https://github.com/luxigo/sshall) 

## Installation

On the machine where you connect the eSATA cables, you must install rawdata-download and the udev rule at the system level with: 
  
        sudo make install-system-tools

The rawdata-downlader script can be copied from the src/bin to the ./bin directory with :

        make install

## Prerequisite

Before running rawdata-downloader for the first time for a given camera unit, you must run "build-modules-list" on the machine where the eSATA cables are connected:

        build-modules-list <destination_path>

This will create in the destination directory, a file named _&lt;MAC_address>/info/rawdata-downloader/modules_ with a table allowing to match the _camera modules_ indexes with the _multiplexer / ssd_ index pairs and _ssd_ serial numbers.

## Usage

        rawdata-downloader <destination_path>

On success, this will create in the destination directory, a sub-folder named _&lt;MAC_address>/raw/sync/&lt;first_timestamp>_ according to the ethernet mac address of the master camera and the oldest transferred mov timestamp , that will receive the remote ssd contents in sub-folders named &lt;camera_index>/

Then the script will return on stdout the _mac address_ from the master camera along with the _oldest timestamp transferred_