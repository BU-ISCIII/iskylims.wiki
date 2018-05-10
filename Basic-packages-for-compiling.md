It will not be possible to handle all packages that are to be installed just through the “yum” package manager. Some of them need to be compiled; thus, the next packages are required.
To install CentOS compiling tools, type the following commands:
```Bash
yum groupinstall “Development tools”
yum install zlib-devel bzip2-devel sqlite sqlite-devel openssl-devel
```
If the aforementioned packages are already installed in your system, move on to the next section.