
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

Create the following directories: 
```Bash
cd /srv/iSkyLIMS
mkdir -p documents/wetlab/BaseSpaceMigrationFiles
mkdir -p documents/wetlab/tmp/recorded
```
To help you in the configuration process, a set of configuration files were defined. Yo can found on /srv/iSkyLIMS/conf directory.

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

