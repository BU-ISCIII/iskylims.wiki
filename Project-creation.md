## Generation of the django project
Let´s first create the django project.

```Bash
cd /srv
#clone the repository and init the submodules.
#clone repository
git clone git@github.com:BU-ISCIII/iSkyLIMS.git
# Step inside your project: init and update submodules
cd iSkyLIMS
git submodule init
git submodule update
```

As you will see looking at your iSkyLIMS directory, the installation of iSkyLIMS comprises the following modules:
* iSkyLIMS_home
* iSkyLIMS-drylab
* iSkyLIMS-wetlab
* django-utils

## Installation of the static files  TBD check this...possibly not applicable
To install iSkyLIMS static files, decompress file ‘static_iSkyLIMS.tar.gz’ to be found in folder ‘static’ of the SVN repository (TBD still here?)
```Bash
cd /srv/iSkyLIMS
tar -xvzf  static_20180514.tar.gz  
rm -f static_20180514.tar.gz
```
