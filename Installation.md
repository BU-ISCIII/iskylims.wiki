## Main dependencies of iSkyLIMS
The iSkyLIMS has been installed on CentOS 6.9. 

Keep in mind that some of the commands/parameters could be different if you are using different Linux distribution. 

CentOS 6.9 uses by default the Apache 2.2 version. There are some differences in the configuration settings when using Apache version 2.4 or higher. Check the documentation information for your current release for the right settings.
 
If you find any problem during the installation or you find any issue, please let us know  [issue](https://github.com/BU-ISCIII/iSkyLIMS/issues) we will happy to help you.

### 1.- Django v2
This development has been carried out on: 
* django v2 (python package: Django (2.0.1))

In case you have an older version, it is required to upgrade it / reinstall it in order to run iSkyLIMS. Some useful information can be found at [Django Project Documentation](https://docs.djangoproject.com/en/2.0/howto/upgrade-version/)

### 2.- Python >= v3.4
Note: Django 2 requires [Python v3.4 and above](https://docs.djangoproject.com/en/2.0/releases/2.0/) to run. In the [following pages](https://github.com/BU-ISCIII/iSkyLIMS/wiki/Python%3A-virtual-environment-and-other-packages) you will learn how to make coexist two versions of Python in the same system through Python package 'virtualenv'