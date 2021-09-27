## Objectives
* Install and configure Linux DHCP services on dhcp01.yourname.local.

## Steps
* First we installed PuTTY through an online website
* To connect via PuTTY, select dhcp01-yourname
* From there we downloaded DHCP by using the command `sudo yum install dhcp`
>* To configure DHCP, you need to open the config files using a text editor such as vi or nano
>* `vi /etc/dhcp/dhcpd.conf`
>>* Within that file we want to add five lines, `option routers 10.0.5.2; option subnet-mask 255.255.255.0; option domain-name "yourname.local"; option domain-name-servers 10.0.5.5.; range 10.0.5.100 10.0.5.150;`
>* DHCP then needs to be started by typing `systemctl start dhcpd` as root
>* To check the status use `systemctl status dhcpd`
>* To enable at boot use `systemctl enable dhcpd`
>* The firewall also needs to be configured to handle DHCP requests
>>* This is down through `firewall-cmd --add-service=dhcp --permanent`
>>* then the firewall needs to be reloaded `firewall-cmd --reload`
>>* To verify type `firewall-cmd --list-all` and make sure DHCP appears under services
>* Lastly, as a privileged user, re-configure networking to use dynamic addressing instead of static

## Deliverable 5
* DHCP is made up of multiple components that all help to keep things running. A client workstation will send out a discovery signal, and an offer will be sent in return in the form of an offer from the client server. From there the client will request the offered IP and receive an acknowledgment, acknowledging that the IP has been received. Leasing is also crucial to DHCP as it determines how long a client will retain that IP address.