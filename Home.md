
# Project: An Internet Café Management System
## Overview
This project aims to create an Internet café management system that includes a billing component, a website for client interaction, a print server, and a proxy server for content filtering and caching.

## Hardware and Software Requirements
### Hardware 
* Windows computers for client machines
* Linux computer for server management
* Canon Pixma TS3100 series printer
* Google Cloud for hosting a virtual Linux machine
### Sofware
* CaféPilot for billing and client management
* Java (JRE 1.8) for running CaféPilot
* Squid proxy server for content filtering and caching
* Common Unix Print System(CUPS)
* Web server software (Apache)
## Installation
### CUPS Print Server
1. Install CUPS print server on the Linux computer using the following command:
> sudo apt-get update
> sudo apt-get install cups
2. Install the Canon Pixma TS3100 series printer drivers specific to your Linux distribution.
3. Connect Linux machine to printer and enable sharing with other computers:
* Open the CUPS web interface in a browser (http://localhost:631) and add the printer.
* Share the printer with other computers on the network by editing the /etc/cups/cupsd.conf file:
>     <Location />
>      Order allow,deny
>      Allow from all
>     </Location>
4. Verify that the printer is shared by accessing it from a Windows client machine.
### Squid Proxy Server
1. Create a virtual Linux machine on Google cloud and install Squid proxy server on it:
* Create a new virtual machine on Google Cloud and install a centOS 7 Linux distribution on it
* Update the package index and install Squid:
>     sudo apt-get update
>     sudo apt-get install squid
2. Configure firewall rules on the proxy to allow connection from my LAN network only and do filtering.
* Edit configuration file (/etc/squid/squid.conf):
>     sudo nano /etc/squid/squid.conf

* Add the following lines in squid.conf:
>     #deny outgoing connections to youtube
>     acl youtube dstdomain .youtube.com
>     http_access deny youtube
>     http_access allow all

>     #allow incoming conections from my local_network only
>     acl localnet src 192.168.2.0/24
>     http_access allow localnet
>     http_access deny all

>     #allow clients connections through port 3128
>     http_port 3128

>     #Enable Caching
>     cache_dir aufs /var/spool/squid 10000 16 256
* Save the changes and run the following command: 
>     service squid restart

3. Configure client machines to use the cloud-based proxy server:
* Update the network settings on each Windows client machine and set the proxy server to the IP address of the Google Cloud virtual machine (34.125.146.158) and port (3128).
* start using the proxy to access the internet.

### CaféPilot Billing and Client Management
1. Install Java Runtime Environment (JRE) 1.8 on both Linux server and Windows client machines.
2. Download and CaféPilot server on Linux server machine:
* Open a terminal and navigate to the installation directory.
* Run the following command to start the CaféPilot server:
>     java -jar cafepilot_server.jar
* Log in as an admin, create user accounts for café clients, and set their usage time.
3. allow incoming connections
* Check if the firewall is active on the linux machine:
>     sudo ufw status
* If firewall is active, allow incoming connections to cafepilot server port:
>     sudo ufw allow 31002/tcp
>     sudo ufw allow 31003/tcp
* Verify that firewall rule was added:
>     sudo ufw status

* Download and run CaféPilot client on Windows client machines as in Linux server machine.
* Configure the client to connect to the Linux server by providing the server's IP address.
* Clients can now log in on the Windows client machines using their accounts created on the Linux server.
### Website
1. Create a website and host it on the Linux server:

* Install Apache on the Linux server machine.
>     sudo apt-get update
>     sudo apt-get install apache2

* Place website files in the appropriate web server directory (/var/www/html).
* Configure the web server to serve the website by running the following command:
>     sudo systemctl start apache2

2. Configure client machines to automatically go to the website as the default webpage on browsers:
* Adjust the browser settings on each Windows client machine to set the website as the default homepage.
## Troubleshooting 
* If the print server is not functioning properly, ensure that the printer drivers are correctly installed and that the Linux machine is sharing the printer with other computers.
* If the Squid proxy server is not filtering content as intended, review the firewall rules and ensure they correctly block access to YouTube.
* If CaféPilot is not working as expected, verify that Java (JRE 1.8) is installed correctly on both the Linux server and Windows client machines. Check the CaféPilot documentation for further troubleshooting steps.
* If the website is not accessible or not loading as the default homepage, confirm that the website files are hosted correctly on the Linux server and that the client machines' browser settings are configured properly.

## Conclusion

The Internet café management system has been successfully set up, including the print server, proxy server, billing system, and website. Clients can now access the internet, print documents, and enjoy a filtered browsing experience. The system provides efficient client management and billing capabilities.



























































sasasa
