## Objectives
* Setup a Windows 2019 Server Core machine to act as a file server.  Use the command line to perform usual local tasks (change the IP, change the server name, etc).  
* Connect to the new server FS01 from AD02 using RSAT and add File Services
## Notes
* We are working on the local administrator in this lab
* to access the config, type `sconfig`
>* The domain, IP, gateway address, and DNS server need to be configured
* The Remote Server Administration Tools(RSAT) can be used to remotely manage a workstation from another domain joined workstation, not a domain controller
* Within the RSAT we used the file service tools, file server, Resource Manager
* From there we added two new users for the share Sales User. This allows us to use the Sales User on our workstation
>* Through the server manager we can create a share that is assigned to our workstation
* To turn on the Remote File management the command `netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes` must be run on the workstation