## Definition of users and groups
Create user ‘django’ and group ‘bioinfo’.
```Bash
useradd django
groupadd bioinfo
```
Add django and apache user to bioinfo group.
```Bash
usermod -a -G bioinfo django
usermod -a -G bioinfo apache
```
**NOTE:** If all the commands are executed by root and apache, bioinfo group might not be needed, but ownership of the application processes must be checked in order to avoid possible permission errors.