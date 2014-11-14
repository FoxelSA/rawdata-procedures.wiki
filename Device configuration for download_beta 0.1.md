## Overview
Here you can find all needed informations to properly set-up the machine on the network with the cameras.

## Network setup

Be sure to use a different ip address for each machines that uses rawdata-procedures, ip must **not** be in the following ip ranges

* 192.168.0.221 - 192.168.0.229
* 192.168.0.5 - 192.168.0.5

To add procedures machine on the network, enter the following command on the terminal, where xxx is your chosen ip address, you can also replace eth0 with your desired network interface, for example if you are using a wireless network use wlan0 instead

    sudo ifconfig eth0:1 192.168.0.xxx

## System tools intallation

Using the makefile of _rawdata-downloader_, the following command as to be executed :+1: 

    # make install-system-tools

at first installation on a given device.