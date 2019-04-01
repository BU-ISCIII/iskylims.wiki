There are two actions that are needed to prepare the prerequisites for iSkyLIMS on your Linux distribution:
- Install additional packages
- Create the user django

### Linux packets installation   
iSkyLIMS installation requires to install additional packages for compiling. 

These will be used in case of CentOS to have Python version 3.6.x

Open a shell to execute the following commands:

**For CentOS** :
```Bash
yum groupinstall “Development tools”
yum install zlib-devel bzip2-devel sqlite sqlite-devel openssl-devel
yum install git libcairo2 libcairo2-dev libpango1.0 libpango1.0-dev wget gnuplot
```

**For Ubuntu** :
```
apt-get update
apt-get install build-essential  
apt-get install libghc-zlib-dev libbz2-dev sqlite3 libsqlite3-dev libssl1.0-dev
apt-get install git libcairo2 libcairo2-dev libpango1.0 libpango1.0-dev wget gnuplot
```

Move to the next step _Create django User_ if the packages mention above are already installed in your system.

### Create django User 

Create user ‘django’ and group ‘bioinfo’.
```Bash
useradd django
groupadd bioinfo
```
Add django and apache user to bioinfo group.

**For CentOS** :
```Bash
usermod -a -G bioinfo django
usermod -a -G bioinfo apache
```
**For Ubuntu** :
```
usermod -a -G bioinfo django
usermod -a -G bioinfo www-data
```