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
In order to register users, there is a [register form](https://github.com/BU-ISCIII/iSkyLIMS/wiki/Introduction) available. Previously, at least one user center has to be defined in the project datase. To do so, go back to the admin panel as before and click on the Centers link.

 <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/customization/centersTable.png" width="100%"/>


## Creation of groups
From the admin panel, required groups 'Admin_iSkyLIMS' (==iSkyLIMS administrators, dealing with services requests in [DRYLAB](https://github.com/BU-ISCIII/iSkyLIMS/wiki/DRYLAB)) and 'WetlabManager' (group to which a manager of the [wetlab](https://github.com/BU-ISCIII/iSkyLIMS/wiki/WETLAB)is assigned to) can be created in:
 <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/customization/groupsTable.png" width="100%"/>

To assign a user to a group, in the admin panel, click on users, 
 <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/customization/usersTable.png" width="100%"/>
click on the concerned user, and select the appropiate groups


## Customization of drylab tables 
TBD

## Customization of the blog 
TBD
