## Users and Groups definition
Create user ‘django’ and group ‘bioinfo’.
```Bash
useradd django
groupadd bioinfo
```
Add django and apache user to bioinfo group.
For CentOS users:
```Bash
usermod -a -G bioinfo django
usermod -a -G bioinfo apache
```
For Ubuntu users:
```
usermod -a -G bioinfo django
usermod -a -G bioinfo www-data
```
**NOTE:** If all the commands are executed by root and apache, bioinfo group might not be needed, but ownership of the application processes must be checked in order to avoid possible permission errors.

## Dependencies installation
In order to install the iSkyLIMS environment the following packages for the management of databases (mariaDB) and programming (Python) are needed:
### MySQL: mariaDB
Editing the next file is required to install mariaDB. 
```Bash
vim /etc/yum.repos.d/mariadb.repo
```
Add the following lines:
```
## Add content to file. IMP:  
#Installed version 10.1 version because bug with mysqlclient 
# (python) bug compilation (cannot find -lmariadb)
# MariaDB 10.1 CentOS repository list - created 2018-02-06 03:42 UTC
# http://downloads.mariadb.org/mariadb/repositories/
[mariadb]
name = MariaDB
baseurl = http://yum.mariadb.org/10.1/centos6-amd64
gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck=1
```
Install mariaDB:
For Centos:
```Bash
yum install MariaDB-server MariaDB-client MariaDB-devel 
```
For Ubuntu:
```Bash
apt-get install software-properties-common
apt-key adv --recv-keys --keyserver hkp://keyserver.ubuntu.com:80 0xF1656F24C74CD1D8
add-apt-repository 'deb [arch=amd64,arm64,ppc64el] http://mirrors.up.pt/pub/mariadb/repo/10.1/ubuntu bionic main'
apt update
apt install mariadb-server mariadb-client libmariadb-dev libmariadbclient-dev libmariadbd-dev
```

Start service ‘mysql’:
```Bash
/etc/init.d/mysql start
```
Configure mysql:
```Bash
mysql_secure_installation
```
Firstly, the script asks for the current password of the super user of mariaDB (“Enter current password for root (enter for none):”
Since no one has been introduced so far, just press “enter”. Then, answer “y” to the next questions and for the one demanding the root password, type the password you choose.
Next step involves the definition of the django user in the database of mariaDB. To do so the following steps will be performed:
```Bash
mysql -u root -p 
## enter the root password defined before
```
Once in mysql, choose a password (let's refer to it as the _chosen-password_. Note that you will reuse it in a further step) and type the following commands:
```SQL
CREATE USER 'django'@'localhost' IDENTIFIED BY '<chosen-password>'; -- as an example, if the chosen password was axltl25T*0, you would type ...IDENTIFIED BY 'axltl25T*0';

GRANT ALL PRIVILEGES ON * . * TO 'django'@'localhost';
```
Finally, let’s define the iSkyLIMS database:
```SQL
CREATE DATABASE iSkyLIMS;
# The next command is recommended as may or may not be needed depending on the installation.
ALTER DATABASE `iSkyLIMS` CHARACTER SET utf8;
```
### Installation of Python
CentOS 6.9 uses Python version 2.6.6. However, iSkyLIMS has been developed for Python version 3.
As a result, version 3.6.4 is required for iSkyLIMS to work. This new version we are going to install will not delete the existing version in the virtual machine: both will be available. To accomplish this, the following steps must be performed:
Download of Python version 3.6.4
```Bash
cd /opt
mkdir -p python/3.6.4
wget https://www.python.org/ftp/python/3.6.4/Python-3.6.4.tgz
tar -xvf Python-3.6.4.tgz
cd Python-3.6.4
```
Installation of Python

```Bash
# Install without overriding previous python version
./configure --enable-shared --prefix=/opt/python/3.6.4
make install
```
Once the new version of Python installed, the library has to be added to the path.
```Bash
# Add library path to system library environment.
# A new line with: /opt/python/3.6.4/lib
vim /etc/ld.so.conf 
# To activate execute
ldconfig
``` 
In case you use Ubuntu this gets lot easier:
```Bash
apt install python3 python3-pip
```