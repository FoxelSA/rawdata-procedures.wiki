## Overview - rawdata-procedures 1.0

The _rawdata-procedures_ scripts suite is dedicated to camera raw data processing. It allows to perform the necessary steps to download and prepare camera incomming data for more advenced processing. It includes raw data downloads from the device, the initial segmentation based on device logs and data preprocessing such as image extraction.

## Presentation

The script suite is architectured around a super-script that is responsible for sub-script calling in the order defined by the raw data procedure. The following page is explain how the super-script is used : 

* [rawdata-procedures](rawdata-procedures_beta 0.1)

The following pages gives access to the documentation that is related to each sub-script that enter the procedure performed by the previous super-script : 

* [rawdata-autoseg](rawdata-autoseg_beta 0.1) <br>
* [rawdata-downloader](rawdata-downloader_beta 0.1) <br>
* [rawdata-jp4preview](rawdata-jp4preview_beta 0.1) <br>
* [rawdata-jp4table](rawdata-jp4table_beta 0.1) <br>
* [rawdata-jp4trasher](rawdata-jp4trasher_beta 0.1) <br>
* [rawdata-dbpusher](rawdata-dbpusher_beta 0.1) <br>
* [rawdata-movsplit](rawdata-movsplit_beta 0.1)

Each sub-script can be used separatly, without the super-script, in order to reprocess specific part of the overall procedure. Note that, for the download script, the following configuration as to be followed : 

* [Device configuration for download](Device configuration for download_beta 0.1)

For the jp4preview, jp4table and movsplit scripts, the following configuration as to be followed :

* [GNU parallel configuration](GNU parallel configuration_beta 0.1)

For the dbpusher script, the following configuration as to be followed :

* [rawdata-dbpusher configuration](rawdata-dbpusher configuration_beta 0.1)

## Development

The _rawdata-procedures_ current release is 1.0 (v1.0). The master branch contains the current beta version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

The _rawdata-procedures_ has been validated under Ubuntu 14.04 LTS and comes with the following package dependencies : 

* __build-essential__
* __inotify-tools__
* __rsync__
* __python (2.7.6)__
* __python-pip__
* __python-mysqldb__
* __exifread__ using the following command `# pip install exifread`
* __imagemagick__
* __libjpeg-turbo-progs__ 
* __dcraw__
* __parallel__
* __mencoder__
* __libraw-bin__ `binaries are located in /usr/lib/libraw/ after installation`

The _rawdata-procedures_ comes also with the following external dependencies : 

* __movie2dng (1.0)__ <[github repository](https://github.com/FoxelSA/movie2dng/tree/v1.0.0)>
* __pycheckjpeg 1.0.1__ <[github repository](https://github.com/FoxelSA/pycheckjpeg/tree/v1.0.1)>
* __sshall (master)__ <[github repository](https://github.com/luxigo/sshall)>
* __csps-suite 0.4.1__ <[github repository](https://github.com/FoxelSA/csps-suite/tree/v0.4.1)>

that have to be installed following their own documentation.

## Compilation

To clone the repository, use the command : 

    $ git clone https://github.com/FoxelSA/rawdata-procedures.git
    $ cd rawdata-procedures
    $ git checkout v1.0

To build the binaries directory using make, use the command : 

    $ make clean && make

To install or uninstall the binaries on the local computer, use the command : 

    # make install
    # make uninstall