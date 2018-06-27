Some of the software packages requested by iSkyLIMS are not available through the “yum” package manager. They need to be compiled.

The following CentOS packages are needed for this propose:
```Bash
yum groupinstall “Development tools”
yum install zlib-devel bzip2-devel sqlite sqlite-devel openssl-devel
```
Move to the next section if the packages mention above are already installed in your system.