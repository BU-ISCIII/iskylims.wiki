### Python virtual environment installation
Create a virtual environment to execute iSkyLIMS.

**For CentOS**:
```Bash
cd /opt/python/3.6.4/bin
./pip3 install virtualenv 
```
**For Ubuntu**:
```Bash
pip3 install virtualenv 
```

Once the virtual environment software is installed you need to activate it.

**For CentOS**:
```Bash
cd /srv/iSkyLIMS
/opt/python/3.6.4/bin/virtualenv --python=/opt/python/3.6.4/bin/python3.6 virtualenv
```
**For Ubuntu**:
```Bash
cd /srv/iSkyLIMS
virtualenv --python=/usr/bin/python3 virtualenv
```
### Packets installation on Virtual environment
To step into Python virtual environment, type:
```Bash
source virtualenv/bin/activate
```

_Install the required python packets executing the file which contains the packet list to be installed by typing:_
```Bash
pip install -r conf/pythonPackagesRequired.txt
deactivate
```

### Interop Installation
Download and install binaries corresponding to [InterOp Illumina software](https://github.com/Illumina/interop/).
```Bash
cd /opt

wget https://github.com/Illumina/interop/releases/download/v1.1.4/InterOp-1.1.4-Linux-GNU.tar.gz

tar -xvf  InterOp-1.1.4-Linux-GNU.tar.gz
ln -s InterOp-1.1.4-Linux-GNU interop
```
Add interop to your PATH variable:
```Bash
ln -s /opt/interop/bin/* /usr/bin
```

### Create iSkyLIMS project inside Django  (pay attention to the final dot!)
```Bash
cd /srv/iSkyLIMS
source virtualenv/bin/activate
django-admin startproject iSkyLIMS .
```

(SECRET_KEY has been generated and it is stored in /srv/iSkyLIMS/iSkyLIMS/settings.py. Write down your **SECRET_KEY** because you will need it later)
 
### Preset configuration files
To assist in the configuration process, a set of configuration files comprising most of the required settings (ready for service) has been prepared. It can be found in directory /srv/iSkyLIMS/conf

Remark: there is no problem in overwriting the default configuration files.

1. Create the following directories: 
```Bash
cd /srv/iSkyLIMS
mkdir -p documents/wetlab/BaseSpaceMigrationFiles
mkdir -p documents/wetlab/tmp/recorded
```

2. copy configuration files ‘**settings.py**’ and ‘**urls.py**’ from folder ‘/srv/iSkyLIMS/conf’ to folder ‘/srv/iSkyLIMS/iSkyLIMS’
```Bash
cp /srv/iSkyLIMS/conf/settings.py /srv/iSkyLIMS/iSkyLIMS/
cp /srv/iSkyLIMS/conf/urls.py /srv/iSkyLIMS/iSkyLIMS/
```


3. copy configuration files ‘**index_file**’ from folder ‘/srv/iSkyLIMS/conf’ to folder ‘/srv/iSkyLIMS/documents/wetlab/’
```Bash
cp /srv/iSkyLIMS/conf/index_file /srv/iSkyLIMS/documents/wetlab/
```

4. copy (and rename) configuration file ‘**settings_zinnia.py**’ from folder ‘/srv/iSkyLIMS/conf’ to folder ‘/srv/iSkyLIMS/virtualenv/lib/python3.6/site-packages/zinnia/settings.py’
```Bash
cp /srv/iSkyLIMS/conf/settings_zinnia.py /srv/iSkyLIMS/virtualenv/lib/python3.6/site-packages/zinnia/settings.py
```

5. copy (and rename) configuration file ‘**admin_zinnia_wymeditor.py**’ from folder ‘/srv/iSkyLIMS/conf’ to folder  ‘/srv/iSkyLIMS/virtualenv/lib/python3.6/site-packages/zinnia_wymeditor/admin.py’
```Bash
cp /srv/iSkyLIMS/conf/admin_zinnia_wymeditor.py /srv/iSkyLIMS/virtualenv/lib/python3.6/site-packages/zinnia_wymeditor/admin.py
```

