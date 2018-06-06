
## Custom settings in config file 'settings.py'
### Settings.py description
File 'settings.py' is the main configuration source for a Django project. It contains all the information about the database, applications, middleware, media and static folders, etc.
Although we provide a functional configuration, some insight into the file is needed for possible modification or problems resolution. For this purpose most parameters in the file are well commented and pointed to Django documentation


```Bash
vim /srv/iSkyLIMS/iSkyLIMS/settings.py
```

### Add your secret key
In file 'iSkyLIMS/settings.py', update variable SECRET_KEY with the value you [note down](https://github.com/BU-ISCIII/iSkyLIMS/wiki/Python%3A-virtual-environment-and-other-packages) before


### Add authorized access IP addresses
In file ‘iSkyLIMS/settings.py’, edit variable ALLOWED_HOSTS to include the IP addresses from which access is desired. To do so, type the following: 

Modify the following line adding the fully qualified domain name of the machine (FQDN) expressed as the machine name followed by the domain name (as in 'machine.isciii.es').
```Bash
ALLOWED_HOSTS = ['localhost','127.0.0.1', '<(virtual) machine name>']
```
### Database configuration
Several databases can be configured for Django. Our project only use one, and in development is configured in the same machine that the application. In the settings provided in the 'Conf' directory there is an example of a local configuration. If the database is located in another service the configuration must be the following:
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
```Bash
cd /srv/iSkyLIMS
source virtual/bin/activate
./manage.py crontab add 
```

NOTE:  Please be aware that the user that executes the crontab **MUST **belong to the same group as APACHE user.
NOTE2: if this is the first time executing `./manage.py crontab` and you encounter error "no crontab for <user>", continue with this tutorial a few lines: after execution of `python manage.py runserver 0:8000`, try `./manage.py crontab` again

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
python manage.py makemigrations iSkyLIMS_drylab iSkyLIMS_wetlab django_utils iSkyLIMS_home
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
```SQL
MariaDB [iSkyLIMS]> UPDATE django_site SET domain="<machine_name>.<domain_where_it_belongs>", name="<machine_name>" WHERE id=1;
```
After that, execute the following command:
```SQL
mysql_tzinfo_to_sql /usr/share/zoneinfo | mysql -u root -p mysql
```

Check that no errors are returned during execution of the command.

