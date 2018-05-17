## Preset configuration files
To assist in the configuration process, a set of configuration files comprising most of the required settings (ready for service) has been prepared. 

Remark: there is no problem in overwriting the default configuration files.

1. copy configuration files ‘**settings.py**’ and ‘**urls.py**’ from TBD (still here?)folder ‘conf’ of the SVN repository to folder ‘/srv/iSkyLIMS/iSkyLIMS’
1. copy (and rename) configuration file ‘**settings_zinnia.py**’ from TBD folder ‘conf’ of the SVN repository to ‘/srv/iSkyLIMS/virtualenv/lib/python3.6/site-packages/zinnia/settings.py’
1. copy (and rename) configuration file ‘**admin_zinnia_wymeditor.py**’ from TBD folder ‘conf’ of the SVN repository to ‘/srv/iSkyLIMS/virtualenv/lib/python3.6/site-packages/zinnia_wymeditor/admin.py’
1. copy (and rename) configuration file ‘**admin_zinnia_wymeditor.py**’ from TBD folder ‘conf’ of the SVN repository to ‘/srv/iSkyLIMS/virtualenv/lib/python3.6/site-packages/zinnia_wymeditor/admin.py’



## Custom settings in config file 'settings.py'
### Settings.py description
File 'settings.py' is the main configuration source for a Django project. It contains all the information about the database, applications, middleware, media and static folders, etc.
Although we provide a functional configuration, some insight into the file is needed for possible modification or problems resolution. For this purpose most parameters in the file are well commented and pointed to Django documentation
### Add authorized access IP addresses
In file ‘iSkyLIMS/settings.py’, edit variable ALLOWED_HOSTS to include the IP addresses from which access is desired. To do so, type the following: 
```Bash
vim /srv/iSkyLIMS/iSkyLIMS/settings.py
```

Modify the following line adding the fully qualified domain name of the machine (FQDN) expressed as the machine name followed by the domain name (as in “machine.isciii.es”).
```Bash
ALLOWED_HOSTS = ['localhost','127.0.0.1', <(virtual) machine name>]
```
### Database configuration
Several databases can be configured for Django. Our project only use one, and in development is configured in the same machine that the application. In the settings provided in TBD (where?) the svn repository there is an example of a local configuration. If the database is located in another service the configuration must be the following:
```Bash
DATABASES = {
         ‘default’:{
                ‘ENGINE’:’django.db.backends.mysql’,
                ‘HOST’: ‘DB_MACHINE_IP’,
                ‘USER’: ‘django’, 
                ‘PASSWORD’:’<your_desired_passwd>’,
                ‘PORT’:’3306’,
                ‘NAME’: ‘iSkyLIMS’,
         }
}
```

### Crontab configuration
iSkyLIMS uses a Django-crontab module for configuring crontab jobs. This is used in order to retrieve files from the NGS_Data samba resource when a new sequencing run is set. Two crontabs are configured in settings.py file for this purpose, one which run every five minutes with an offset of two minutes and one that runs every five minutes. This intervals should be optimized once the application starts receiving real data.
cd /srv/iSkyLIMS
source virtual/bin/activate
./manage.py crontab add 

NOTE:  Please be aware that the user that execute the crontab MUST belong to the same group as APACHE user.








## Implementation of the database structure used by iSkyLIMS




## Loading iSkyLIMS with information