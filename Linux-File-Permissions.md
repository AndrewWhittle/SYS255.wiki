* `groupadd groupName`
>* Creates a new group called groupName
* `usermod -aG groupName userName`
>* Adds a userName to groupName
* `gpasswd -d userName groupName`
>* Removes userName from groupName
* rwx permissions are made up of four sections
>* At the beginning:
>>* "-" = file
>>* "d" = directory
>>* "l" = link
>* second section is for owners, then members of the group, then others
>>* r stands for read
>>* w stands for write
>>* x stands for execute
* `chmod +rwx fileName`
>* Adds rwx permissions for the owner of filename
* `chmod -rx fileName`
>* removes permissions for the owner
* `chmod g+w fileName`
>* adds permissions for the members of the group(in this case adds write)
* `chmod o-rw fileName`
>* removes permissions for the others(in this case removes read and write)
* `chmod a=r fileName`
>* givers read permission to everyone
* `chmod ugo+rwx fileName`
>* gives read, write, execute permissions to all users 
* `chown userName fileName`
>* change ownership of fileName to userName