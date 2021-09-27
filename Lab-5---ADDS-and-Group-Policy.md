## Objectives
* Create an organizational unit (OU) in our domain.
* Create a group policy that enforces various options.
* Apply settings to the groups and computers in the newly created OU.

## Steps
* Within the Server Manager there are tabs to view the Active Directory Users and Computers as well as Group Policy Management
>* Within Active Directory Users and Computers we created OU's for SYS255 then within that OU we created three OU's titled accounts, computers, and groups
>>* Users were created and placed within accounts and our workstation was moved into computers
>>* For groups we created "custom-desktop"
>* Within Group Policy Management we created a group policy object(GPO)
>>* our group custom desktop was added to the security filtering so that any changes made to this GPO will affect the group
>>>* In this instance we nuked the recycling bin by editing the GPO and finding the folder labeled desktop and changing the "Remove Recycle Bin icon from desktop" to on

## Deliverable 4
* To prepare for next week's assignments I will be going back through all the labs we've had so far and edit my GitHub wiki to better detail what we went over, as well as cover anything I was confused about. As I'm going back through the assignments I will be refreshing my memory in the VM's as well and reviewing what I feel uncomfortable in.