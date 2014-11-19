## Overview

The _rawdata-procedures_ script is the central, or super-script, of the _rawdata-procedure_ scripts suite. Its role is to manage sub-scripts of the suite in order to perform cameras raw data processing.

The procedure starts with camera raw data downloading in a temporary directory before to be moved in its master allocation. The camera MAC address and the master timestamp, which defines the master allocation, are retrieved during this procedure.

After that, auto-segmentation takes place in order to split the raw data in their natural segmentation defined by the camera logs-files. This procedure is then responsible for segment master allocation and segment allocations directories creation.

The next step consists in creation of the map of the jp4 positions in their mov files. On this basis, the procedure continues with creation of hard-links to mov files in segment allocations in order to know, for each segments, which mov files have to be considered.

The mov files splitting procedure occurs after hard-linking and proceed to jp4 file extraction in order to retrieve segment allocations images. Because of hardware, the next step is about incomplete camera record trashing in order to keep only jp4 files that are able to induce panoramas. The final step is jp4 image previews generation.

## Usage

The _rawdata-procedures_ script expect the following parameters : 

    --download (switch)

    If this switch is given, the download procedure is called in the first
    place.

    --no-split (switch)

    If this switch is given, the procedure stops just before mov file
    splitting in jp4 files.

    --no-preview (switch)

    If this switch is given, the procedure stops just before jp4 images
    previews creation.

    --mount-point

    This allows to specify the mount point of the standard data directory
    structure on the local computer. The default value is /data/.

    --mac-address

    This argument allows to specify the camera MAC address.

    --master-timestamp

    This argument allows to specify the master allocation timestamp.

    --segment-timestamp

    This argument allows to specify the segment allocation timestamp.

If the _--download_ switch is given, it is forbidden to specify a camera MAC address and/or a master timestamp. The countrary is also true, if _--download_ switch is not given, both camera MAC address and master timestamp have to be given.

Because sub-scripts can expect more parameters, that are directly related to their task, this super-script ignore arguments and parameters that are different of those given above, but broadcast them to the called sub-scripts. Those arguments and parameters are summurized here : 

    --no-split (switch)

    This switch induce super-script to stop before mov file splitting.

    --no-debayer (swicth)

    This switch ask for gray-scale previews of jp4 images.

    --keep-intermediates (switch)

    This switch ask to keep intermediates files during auto-segmentation
    process. Otherwise, those files are deleted.

## Demonstration

The standard usage of the script is illustrated as follows : 

    # rawdata-procedure --download

This will performs all steps from raw download from the camera to the generation of the jp4 image previews. If the script have already been exectuted using : 

    # rawdata-procedure --download --no-split

which stops the procedure before _mov_ files splitting, restarting of the procedure from last state is obtained using : 

    $ rawdata-procedure --mac-address MAC --master-timestamp TIMESTAMP

where _MAC_ and _TIMESTAMP_ are known from download procedure. If the restart command is given by : 

    $ rawdata-procedure --mac-address MAC --master-timestamp TIMESTAMP_M \
                        --segment-timestamp TIMESTAMP_S

the continuation of the procedure apply only on the specified (_TIMESTAMP_S_) segment allocation.

## Compilation

The scripts can be moved to binaries directory using its specific makefile by simply typing in its base directory :

    $ make clean && make

The scripts are placed in the local bin directory and is not copied in the rawdata-procedures main bin directory.