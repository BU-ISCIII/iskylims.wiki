## Creation of a superuser
To create a django administrator, from the project root, type
```bash
./manage.py createsuperuser
```

Once created, the administration panel will be accessible for this super user
```Bash
http://<server url>/admin
```
_(Documentation about the admin panel can found at the Django site: https://docs.djangoproject.com/)_

## Feeding the platform with "centers" to which registered users belong
In order to register users, there is a [register form](https://github.com/BU-ISCIII/iSkyLIMS/wiki/Introduction) available. Previously, at least one user center has to be defined in the project datase. To do so:

 <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/customization/centersTable.png" width="100%"/>

