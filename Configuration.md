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

Modify the following line adding the fully qualified domain name of the machine (FQDN) expressed as the machine name followed by the domain name (as in 'machine.isciii.es').
```Bash
ALLOWED_HOSTS = ['localhost','127.0.0.1', '<(virtual) machine name>']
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
iSkyLIMS uses a Django-crontab module for configuring crontab jobs. TBD the two crontabs... still applicable?
```Bash
cd /srv/iSkyLIMS
source virtual/bin/activate
./manage.py crontab add 
```

NOTE:  Please be aware that the user that executes the crontab MUST belong to the same group as APACHE user.

## Verification of iSkyLIMS applications being in working conditions
At this point it is necessary to verify that iSkyLIMS is working correctly before moving forward.
To do so, type the following commands: 
```Bash
cd /srv/iSkyLIMS
source virtualenv/bin/activate
python manage.py runserver 0:8000
```

After execution of the former commands, the next message should appear on the terminal screen:
```Bash
Performing system checks...

System check identified no issues (0 silenced).
March 14, 2018 - 21:50:21
Django version 2.0.2, using settings 'iSkyLIMS.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C
```

To exit this mode, type CRTL + C and come back to the terminal prompt.



## Implementation of the database structure used by iSkyLIMS

Execute the following commands in order to create the database structure. These commands are to be executed within the Python virtual environment.
```Bash
python manage.py migrate
python manage.py makemigrations drylab wetlab utils iSkyLIMS_home
python manage.py migrate 
```
Check that no errors are returned during the execution of each of the former commands.


## Loading iSkyLIMS with information
### Data files
Install the data files via the following commands. Firstly, copy the compressed file in TBD  folder ‘files’ of the SVN repository. 
```Bash
cd /srv/iSkyLIMS
tar -xvzf documents_20180405.tar.gz
rm –f documents_20180405.tar.gz
```

### Loading the database with data
To populate the database, type the following command in the Python virtual environment. Copy the json file from TBD folder ‘db’ of the SVN repository.
```Bash
python manage.py loaddata  sql_iSkyLIMS_v1.0.json
```

From the MariaDB console, update the following fields in table ‘django_site’ of database ‘iSkyLIMS’. Field "domain" corresponds to the machine FQDN  (fully-qualified domain name). Field "name" is just the hostname (as in, for example  domain=” mymachine.isciii.es”, name=”mymachine”)
```Bash
MariaDB [iSkyLIMS]> UPDATE django_site SET domain="<machine_name>.<domain_where_it_belongs>", name="<machine_name>" WHERE id=1;
```
After that, execute the following command:
```Bash
mysql_tzinfo_to_sql /usr/share/zoneinfo | mysql -u root -p mysql
```

Check that no errors are returned during execution of the command.

