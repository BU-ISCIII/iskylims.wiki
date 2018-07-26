
## Custom settings in config file 'settings.py'
### Settings.py description
'settings.py' file is the main configuration for iSkyIMS. It contains information about the database, applications, middleware, media and static folders, etc, that is needed it to run iSkyLIMS.
Although we provide a functional configuration, some values could be different in your system. You can tune to fix your system by editing the file:

```Bash
vim /srv/iSkyLIMS/iSkyLIMS/settings.py
```

### Add your secret key
Look for "SECRET_KEY" and update it with the value you [note write down](https://github.com/BU-ISCIII/iSkyLIMS/wiki/Python%3A-virtual-environment-and-other-packages) before


### Add authorized access IP addresses
Check "ALLOWED_HOSTS" variable to include the IP addresses/DNS name from which access if necessary. 
```Bash
ALLOWED_HOSTS = ['localhost','127.0.0.1', '<your_server_name/your_server_IP_address>']
```
### Database configuration
iSkyLIMS was configured to use mySQL as database. Other database are allowed by changing the "ENGINE" to your database engine. For correct setting values check the django documentation. 

**NOTE:** Specify the 'HOST' name in case your database is not located on the same server. 
The database configuration should be like this:
```Bash
DATABASES = {
         ‘default’:{
                ‘ENGINE’:’django.db.backends.mysql’,
                ‘HOST’: ‘DB_SERVER_IP’,
                ‘USER’: ‘your_database_user’, 
                ‘PASSWORD’:’<your_user_password>’,
                ‘PORT’:’3306’,
                ‘NAME’: ‘iSkyLIMS’,
         }
}
```

### Crontab configuration
iSkyLIMS uses a Django-crontab module for scheduling jobs.
Two crontabs are configured in settings.py file for this purpose, one which run every five minutes with an offset of two minutes and one that runs every five minutes. The intervals setting  has to be changed to optimize on your system.
Note that schedule jobs have to be started by runnuning the following commands
```Bash
cd /srv/iSkyLIMS
source virtual/bin/activate
./manage.py crontab add 
```

NOTE:  Please be aware that crontab **MUST ** be executed on "django" user. If this is not possible on your system it is mandatory that the user has write access to iSkyLIMS folders.

## Verification of iSkyLIMS applications being in working conditions
At this point it could be nice to verify that iSkyLIMS works correctly before moving forward.
Type the following commands to perform this verification: 
```Bash
cd /srv/iSkyLIMS
source virtualenv/bin/activate
python manage.py runserver 0:8000
```
The next message should appear on the terminal screen:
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
python manage.py makemigrations django_utils iSkyLIMS_wetlab iSkyLIMS_drylab
python manage.py migrate 
```
Check that no errors are returned during the execution of each of the former commands.

## Configuration of the DB
From the MariaDB console, update table ‘django_site’ of database ‘iSkyLIMS’ as follows:
```SQL
MariaDB [iSkyLIMS]> UPDATE django_site SET domain="not_used_so_far.isciii.es", name="not_used_so_far" WHERE id=1;
```
(Field "domain" corresponds to a generic machine FQDN  (fully-qualified domain name). Field "name" is just the hostname (as in, for example  domain=” mymachine.isciii.es”, name=”mymachine”)

After that, execute the following command:
```SQL
mysql_tzinfo_to_sql /usr/share/zoneinfo | mysql -u root -p mysql
```

Check that no errors are returned during execution of the command.
