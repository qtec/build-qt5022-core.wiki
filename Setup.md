# Setup

To start using your camera all you need is:

* Qtechnology Camera with your preferred head
* Bootable media (CFAST, USB stick...) with our Reference Distribution.
* Power supply (**24VDC min. 45W or 65W if using Discrete GPU**)
* USB Mouse and Keyboard (for local use)
* Mini Display Port to HDMI/DVI connector ... (must be an **active** converter, please contact us for a list of tested converters).
* Ethernet cable (for remote use)


## Basic setup

Watch this video:

[![Setup](https://img.youtube.com/vi/Ukknwh3tPIk/0.jpg)](https://www.youtube.com/watch?v=Ukknwh3tPIk)

### Connecting the bootable media

### CFAST

1.  Remove any USB pendrive
1.  Unscrew the CFAST cover
![Unscrew](img/CFAST1.JPG)
1.  Connect the CFAST (verify the orientation)
![Connect](img/CFAST2.JPG)
1.  Screw the cover back again

### USB pendrive

1. Remove any CFAST media
1. Connect the USB to any of the USB connectors

> Please note that the performance of the USB stick is very limited compared to the CFAST


## Local use

1. Connect a USB keyboard and mouse to the camera. If there are not enough free USB connections, a USB hub might be used. Please connect the **slowest** devices to the hub (keyboard, mouse). For a list of tested USB hubs please contact us.
1. Connect the Mini DisplayPort converter to the camera then connect the screen to the converter.
1. Connect the power supply on the right (PWR) socket.
1. Wait for the green LED on the IO side to blink (heartbeat)
![Ready](img/ready.JPG)
> Please note that the screen must be connected to the camera **before** the camera is powered. 

## Remote use  (with Internet access)

1. Connect an Ethernet cable with access to the Internet to ETH-A 
1. Connect the power supply on the right (PWR) socket.
1. The camera will obtain an IP via DHCP

> Please note that the Ethernet cable must be connected to the camera **before** the camera is powered. Once the camera has booted you can obtain the camera IP running the command ifconfig

## Remote use  (with local access)

1. Connect an Ethernet cable with access to the Internet to ETH-B
1. Connect the power supply on the right (PWR) socket.
1. The camera can be accessed on the IP 10.100.10.100

### Backside connections

1.  Backside and M12 connections
![Backside](img/back.png)

