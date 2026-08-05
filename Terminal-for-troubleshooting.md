# Setup and use a dedicated terminal
In order to efficiently troubleshoot operating system, network, and application software issues on a Roboquest robot, it's necessary to have a dedicated tool available. This tool will have all the useful network and console connectivity. It will also have the suite of software tools needed for troubleshooting the application software.

## Hardware setup

The object for the hardware is to be as inexpensive and familiar as possible. It will be an ubuntu system, with which many of the students and instructors will be unfamiliar. Both the students and the instructors should be able to build and then use one of these terminals with their own robot(s).

The hardware required for the terminal is as follows:

* Small footprint portable Intel- or AMD-based computer
  * at least 4 GB RAM
  * NVMe or other solid-state disk device
  * at least 32 GB of disk space
  * two RJ-45 wired Ethernet interfaces
  * one 802.11 abn WiFi interface
  * at least four USB3.X interfaces
  * one full-size HDMI interface
* USB-to-FTDI device
  * USB cable
  * at least Gnd, Tx, Rx, and Vcc
  * capable of supplying 3.3 and 5 VDC
  * at least four 0.1 inch jumper cables
* Ethernet RJ45 patch cable, one meter
* Ethernet RJ45 patch cable, three meter
* USB3.X microSD card reader/writer

## OS installation and configuration
### ubuntu OS
  The robot Raspberry Pi 4B uses Debian 11 Bullseye, but the Roboquest application software requires ubuntu 22.04 jammy
  1. Install ubuntu 22.04 Jammy, either to the whole disk or as a dual-boot option
      1. Select the minimal desktop installation
      1. Create the user "roboquest"
      1. Install the third party components
  1. Reboot the computer after installation is complete
  1. Don't upgrade to ubuntu 24
  1. Upgrade the ubuntu packages
  1. add udev rules for USB-to-FTDI in the file /etc/udev/rules.d/52-rqterminal.rules
```
KERNEL=="ttyUSB[0-9]*", ATTRS{serial}=="*", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", SYMLINK+="pi_console", MODE="0666"
```
  1. install minicom, curl, and openssh-server using apt-get
  1. set ssh port to 2468 in /etc/ssh/sshd_config
  1. add "roboquest" to the groups: dialout, tty, and video in the file /etc/group

### Network configuration
The terminal is configured to connect via a wired Ethernet interface to an Internet-connected router. That will enable connectivity with the ZeroTier VPN. The terminal will have a second wired Ethernet interface which will be used to connect with the robot's Raspberry Pi.

  1. use nmtui to assign intuitive names to the wired Ethernet interfaces

### ZeroTier VPN
  1. install ZeroTier client and connect to the Roboquest Troubleshooting network 9f77fc393ef87c55

### Network troubleshooting
The ROS application software uses multicast network communication. To verify the multicast functionality, use [ROS network troubleshooting](https://github.com/billmania/roboquest_core/wiki/ROS-network-troubleshooting).

## ROS software installation
  1. Install ROS2 Humble Desktop