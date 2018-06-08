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


