## Generation of the django project
Let´s first create the django project.

```Bash
# Move to /srv
cd /srv/

#clone the repository and init the submodules.
#clone repository
git clone git@github.com:BU-ISCIII/iSkyLIMS.git
# Init and update submodules
cd iSkyLIMS
git submodule init
git submodule update


# Create Django project (mind the dot at the end of the command...)
django-admin startproject iSkyLIMS .
```

## Installation of the iSkyLIMS software
The installation of iSkyLIMS comprises the following projects (TBD Still like this?):
* iSkyLIMS_home
* drylab
* wetlab
* utils

## Installation of the static files  TBD check this...
To install iSkyLIMS static files, decompress file ‘static_iSkyLIMS.tar.gz’ to be found in folder ‘static’ of the SVN repository (TBD still here?)
```Bash
cd /srv/iSkyLIMS
tar -xvzf  static_20180514.tar.gz  
rm -f static_20180514.tar.gz
```
