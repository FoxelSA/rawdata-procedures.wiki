## Overview

The _rawdata-autoseg_ sub-script is responsible of proceeding to master allocations auto-segmentation. It starts by camera logs-files verification and validation in order to remove any kind of discrepancy. The validated logs-files are then analyzed to detect natural segmentation of the different camera capture sessions. The defined auto-segments are then broadcasted in their respective segment allocation folder contained in the sgement master allocation. The sub-script also triggers CSPS processing of each created auto-segments.

## Usage

The _rawdata-autoseg_ script expect the following parameters : 

    --download/--snapshot (switch)

    If one of those switch is given, the script knows that a
    segmentation is necessary, even if a previous one was already
    performed with a different master allocation directory content.
    Those switch cannot be given at the same time.

    --keep-intermediates (switch)

    This switch ask to keep intermediates files during auto-
    segmentation process. Otherwise, those files are deleted.

    --avoid-audit (switch)

    This switch allows to discare logs-files auditing at each step
    of the logs-files pre-processing.

    --mount-point

    This allows to specify the mount point of the standard data
    directory structure on the local computer.

    --mac-address

    This argument allows to specify the camera MAC address.

    --master-timestamp

    This argument allows to specify the master allocation timestamp.

## Demonstration

Considering the following command : 

    $ rawdata-autoseg --mount-point /some/path/ \
                      --mac-address AA:BB:CC:DD:EE:FF \
                      --master-timestamp 1400686704

the master allocation of the camera pointed by the given MAC address and by the given master timestamp is auto-segmented, the standard directory structure mount point being given by _/some/path/_.

## Compilation

The scripts can be moved to binaries directory using its specific makefile by simply typing in its base directory :

    $ make clean && make

The scripts are placed in the local bin directory and is not copied in the rawdata-procedures main bin directory.