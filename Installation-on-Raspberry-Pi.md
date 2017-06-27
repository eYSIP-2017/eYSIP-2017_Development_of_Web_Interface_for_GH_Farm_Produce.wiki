# Installation:
**Setting up Raspberry Pi**
  * _Installation of Raspbian OS on Raspberry Pi_

    * [Download](https://www.raspberrypi.org/downloads)

    * [Installation]( https://www.raspberrypi.org/documentation/installation/installing-images)

  * _Setting Up Raspberry Pi_
     * You can operate the Pi by connecting a Monitor, keyboard and mouse to the pi via the HDMI and USB ports.
(If a monitor is not available you can control the pi remotely via [SSH](https://www.raspberrypi.org/documentation/remote-access/ssh/) or [VNC](https://www.raspberrypi.org/documentation/remote-access/vnc/))

     * [Connect Raspberry Pi to the Internet](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md)

     * Setup

     Copy raspberrypi folder to any directory and open up a terminal in that directory and enter
     ```
     sudo ./setup.sh
     ```
     This should install all the required packages and setup the GH Farm Client for raspberrypi.

     (You may be asked to enter password if the shell does not have root privileges)

  * _Completion_

    * Connect the Raspberry Pi to the smart weighing machine and restore all the connections.
         (Please refer last year's [repo](https://github.com/Ankurrpanwar26/eYSIP-2016-Farm-Produce-Logging-and-Monitoring/blob/master/Final%20Report/EYSIP_final.pdf) to get more details about the weighing machine and connections)
    * Reboot the Raspberry Pi, the screen of the smart weighing machine should boot-up.
