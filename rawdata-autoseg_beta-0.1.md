## Overview

The _rawdata-autoseg_ sub-script is dedicated to proceed to raw data master allocation segmentation. It starts by camera logs-files verification in order to remove any kind of discrepency that can occur. The verified logs-files are than analyze to detect natural segmentation of the different camera capture sessions. The segments are then broadcasted in their standard segment master folder. Each segment is the broadcasted in its relative segment directory.

## Usage

## Demonstration

## Compilation

The scripts can be moved to binaries directory using its specific makefile by simply typing in its base directory :

	make clean && make all

The scripts are placed in the local bin directory and is not copied in the rawdata-procedures main bin directory.