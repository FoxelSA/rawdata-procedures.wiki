## Overview

The _rawdata-autoseg_ sub-script is dedicated to proceed to raw data master allocation segmentation. It starts by camera logs-files verification in order to remove any kind of discrepency that can occur. The verified logs-files are than analyze to detect natural segmentation of the different camera capture sessions. The segments are then broadcasted in their standard segment master folder. Each segment is the broadcasted in its relative segment directory.

## Usage

The _rawdata-autoseg_ script expect the following parameters : 

    --download (switch)

    If this switch is given the script knows that a segmentation is necessary,
    even if a previous one was already performed with different master allocation
    directory content.

    --mount-point

    This allows to specify the mount point of the standard data directory
    structure on the local computer.

    --mac-address

    This argument allows to specify the camera MAC address.

    --master-timestamp

    This argument allows to specify the master allocation timestamp.


## Demonstration

Considering the following command : 

    rawdata-autoseg --mount-point /some/path/ \
                    --mac-address AA:BB:CC:DD:EE:FF \
                    --master-timestamp 1400686704

the master allocation pointed by _1400686704_ timestamp is auto-segmented for the camera pointed by _AA:BB:CC:DD:EE:FF_ MAC address, the standard directory structure mount point being given by _/some/path/_.

## Compilation

The scripts can be moved to binaries directory using its specific makefile by simply typing in its base directory :

	make clean && make all

The scripts are placed in the local bin directory and is not copied in the rawdata-procedures main bin directory.