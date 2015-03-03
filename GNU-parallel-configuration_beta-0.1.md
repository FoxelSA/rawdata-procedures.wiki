## Overview
Here you can find all needed informations to properly set-up GNU parallel on the network for the scripts.

## Config files location
The files are located in

    /(MOUNT POINT)/system/etc/ssh-configs/rawdata-procedures/

You have 3 configuration files in the specified folder

* rawdata-jp4preview.conf
* rawdata-jp4table.conf
* rawdata-movsplit.conf

## Template
The synthax are __threads__/__user__@__host__

    # Worker 1 with 5 threads
    5/foxel@192.168.1.130

    # Worker 2 with 10 threads
    10/foxel@192.168.1.131
    
    # Local computer with 2 threads
    2/:

## Set-up notes
You also need to copy the SSH key of the master machine (machine where rawdata-procedures are executed) to all workers in your configurations in order to allow commands execution, for example:

    ssh-copy-id foxel@192.168.1.130

