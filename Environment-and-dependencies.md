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
```Bash
yum install MariaDB-server MariaDB-client MariaDB-devel 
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
Once in mysql, type the following commands:
```SQL
CREATE USER 'django'@'localhost' IDENTIFIED BY 'django77';
GRANT ALL PRIVILEGES ON * . * TO 'django'@'localhost';
```
Finally, let’s define the iSkyLIMS database:
```SQL
CREATE DATABASE iSkyLIMS;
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
### Installation of Python virtual environment
A virtual environment where to execute Python3 will be created to allow us the execution of Python version 3 without impacting the current Python version.
```Bash
cd /opt/python/3.6.4/bin
./pip3 install virtualenv 
```
Let’s create the virtual environment where iSkyLIMS will be executed.
```Bash
mkdir /srv/iSkyLIMS
cd /srv/iSkyLIMS
/opt/python/3.6.4/bin/virtualenv --python=/opt/python/3.6.4/bin/python3.6 virtualenv
```
To step into Python virtual environment, type:
```Bash
source virtualenv/bin/activate
```
Following we will install every Python package required:
```
asn1crypto (0.23.0)
bcrypt (3.1.4)
biopython (1.70)
cryptography (2.1.1)
Django (2.0.1)
django-blog-zinnia (0.20)
django-crispy-forms (1.7.0)
django-crontab (0.7.1)
django-js-asset (1.0.0)
django-mptt (0.9.0)
django-mptt-admin (0.5.0)
encoding (1.0.0)
interop (1.0.25)
mod-wsgi (4.5.17)
mysqlclient (1.3.10)
paramiko (2.3.1)
pysmb (1.1.22)
zinnia-wysiwyg-wymeditor (1.2)
```
Just download requirements.txt file in the repo and type:
```Bash
pip install -r requirements.txt
```
### Installation of interop
Download and install binaries corresponding to [InterOp Illumina software](https://github.com/Illumina/interop/).
```Bash
deactivate
cd /opt

wget 
https://github.com/Illumina/interop/releases/download/v1.1.4/InterOp-1.1.4-Linux-GNU.tar.gz

tar -xvf  InterOp-1.1.4-Linux-GNU.tar.gz
ln -s InterOp-1.1.4-Linux-GNU interop
```
Once downloaded, they must be added to variable PATH with your favorite method, for example:
```Bash
ln -s /opt/interop/bin/* /usr/bin
```