iSkyLIMS uses MySQL/mariaDB as database to store all information. 

### MySQL: mariaDB installation
**For CentOS:**

Edit the next file to add mariaDB repository. 
```Bash
sudo vim /etc/yum.repos.d/mariadb.repo
```
Add the following lines:
```
## Add content to file. IMP:  
#Installed version: 10.1 version because bug with mysqlclient 
# (python) bug compilation (cannot find -lmariadb)
# MariaDB 10.1 CentOS repository list - created 2018-02-06 03:42 UTC
# http://downloads.mariadb.org/mariadb/repositories/
[mariadb]
name = MariaDB
baseurl = http://yum.mariadb.org/10.1/centos6-amd64
gpgkey=https://yum.mariadb.org/RPM-GPG-KEY-MariaDB
gpgcheck=1
```
Once the repository path is added, install mariaDB using yum

```Bash
sudo yum install MariaDB-server MariaDB-client MariaDB-devel 
```

**For Ubuntu:**
```Bash
sudo apt-get install software-properties-common
sudo apt-key adv --recv-keys --keyserver hkp://keyserver.ubuntu.com:80 0xF1656F24C74CD1D8
sudo add-apt-repository 'deb [arch=amd64,arm64,ppc64el] http://mirrors.up.pt/pub/mariadb/repo/10.1/ubuntu bionic main'
sudo apt update
sudo apt install mariadb-server mariadb-client libmariadb-dev libmariadbclient-dev libmariadbd-dev
```

### Start database service
Start the MySQL service by typing:
```Bash
sudo /etc/init.d/mysql start
```
### Configure mysql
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
CREATE USER 'django'@'localhost' IDENTIFIED BY '<type_your_password>'; -- as an example, if the chosen password was axltl25T*0, you would type ...IDENTIFIED BY 'axltl25T*0';

GRANT ALL PRIVILEGES ON * . * TO 'django'@'localhost';
```
### Create iSkyLIMS database:
```SQL
CREATE DATABASE iSkyLIMS;
# The next command is recommended to execute, to avoid error when trying to store specials characters like accents in database.
ALTER DATABASE `iSkyLIMS` CHARACTER SET utf8;
```