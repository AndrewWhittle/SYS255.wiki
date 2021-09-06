* The Active Domain acts a boss for our workstations
* The server manager can be used as a hug to access IP config, name config etc
* In this lab we're turning ad01 into the active directory
* To accomplish this, in the server manager, under the manage tab, add roles and features
>* This sets the server as the primary domain controller
>* the server must still be promoted though which means creating a new forest
* We then add a DNS record so that we can ping fw01-rubeus by name and not ip
>* through the DNS manager you can create a new host in forward lookup and reverse lookup zones
* Then we need to create new named domain users.
>* these will be used to log into our domain on various workstations
>* before that can happen, the workstations dns server address must be changed from 10.0.5.2 to 10.0.5.5
