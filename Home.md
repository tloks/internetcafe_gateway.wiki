Welcome to the internetcafe_gateway wiki!
# Project: An Internet Café Management System
## Overview
This project aims to create an Internet café management system that includes a billing component, a website for client interaction, a print server, and a proxy server for content filtering and caching.

## Hardware and Software Requirements
*Windows computers for client machines
* Linux computer for server management
* Canon Pixma TS3100 series printer
* Google Cloud for hosting a virtual Linux machine
* CaféPilot for billing and client management
* Java (JRE 1.8) for running CaféPilot
* Squid proxy server for content filtering and caching
* Common Unix Print System(CUPS)
## Installation
### CUPS Print Server
1. Install CUPS print server on the Linux computer using the following command:
    sudo apt-get update
    sudo apt-get install cups
2. Install the Canon Pixma TS3100 series printer drivers specific to your Linux distribution.
3. Connect Linux machine to printer and enable sharing with other computers:
* Open the CUPS web interface in a browser (http://localhost:631) and add the printer.
* Share the printer with other computers on the network by editing the /etc/cups/cupsd.conf file:
    <Location />
     Order allow,deny
     Allow from all
    </Location>
