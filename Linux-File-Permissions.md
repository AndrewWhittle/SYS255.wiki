* `groupadd groupName`
>* Creates a new group called groupName
* `usermod -aG groupName userName`
>* Adds a userName to groupName
* `gpasswd -d userName groupName`
>* Removes userName from groupName
* `chmod +rwx fileName`
>* Changes rwx permissions for the owner of filename
>* rwx permissions are made up of four sections
>* At the beginning:
>>* "-" = file
>>* "d" = directory
>>* "l" = link
>* second section is for owners, then members of the group, then others
>>* r stands for read
>>* w stands for write
>>* x stands for execute