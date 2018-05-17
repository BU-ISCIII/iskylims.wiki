## Generation of the django project
Let´s first create the django project.

```Bash
# Move to /srv
cd /srv/iSkyLIMS

# Create Django project (mind the dot at the end of the command...)
django-admin startproject iSkyLIMS .
```

## Installation of the iSkyLIMS software
The installation of iSkyLIMS comprises the following projects (TBD Still like this?):
* iSkyLIMS_home
* drylab
* wetlab
* utils

To perform the installation, download the tar.gz files from (TBD where?, same procedure?).
```Bash
cd /srv/iSkyLIMS
## Decompress files
tar -xvf drylab_v1.0.0.tar.gz
tar –xvf wetlab_v1.0.0.tar.gz
tar –xvf utils_v1.0.1.tar.gz
tar –xvf iSkyLIMS_home_v1.0.0.tar.gz
## rm tar.gz files
rm -f *.tar.gz
## Changes names
mv iSkyLIMS-drylab-1.0 drylab
mv iSkyLIMS-wetlab-1.0 wetlab
mv django-utils-1.1 utils
mv iSkylims-home-1.0 iSkyLIMS_home
```

## Installation of the static files
To install iSkyLIMS static files, decompress file ‘static_iSkyLIMS.tar.gz’ to be found in folder ‘static’ of the SVN repository (TBD still here?)
```Bash
cd /srv/iSkyLIMS
tar -xvzf  static_20180514.tar.gz  
rm -f static_20180514.tar.gz
```
