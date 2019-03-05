iSkyLIMS installation need some basic packages for compiling, etc.

For CentOS users:
```Bash
yum groupinstall “Development tools”
yum install zlib-devel bzip2-devel sqlite sqlite-devel openssl-devel
```
For Ubuntu users:
```
sudo apt-get install build-essential  
sudo apt-get install libghc-zlib-dev libbz2-dev sqlite3 libsqlite3-dev libssl1.0-dev
```

Move to the next section if the packages mention above are already installed in your system.