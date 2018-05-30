### Installation of Python virtual environment
A virtual environment where to execute Python3 will be created to allow us the execution of Python version 3 without impacting the current Python version.
```Bash
cd /opt/python/3.6.4/bin
./pip3 install virtualenv 
```
Let’s create the virtual environment where iSkyLIMS will be executed.
```Bash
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
    _ (deprecated) encoding (1.0.0)_
interop (1.0.25)

mysqlclient (1.3.10)
paramiko (2.3.1)
pysmb (1.1.22)
zinnia-wysiwyg-wymeditor (1.2)
```
_For the sake of confort, you can install them in just one pass: just type:_
```Bash
pip install -r conf/pythonPackagesRequired.txt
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