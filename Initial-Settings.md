## Define Django admin user
To take all benefits of django admin system you must create a django administrator. Execute the following commands to create admin user.
```bash
cd /srv/iSkyLIMS
source virtualenv/bin/activate
./manage.py createsuperuser
```

Once user is created, open your web browser and type in the url or IP address : 
```Bash
http://<server_name/ip_address>/admin
```
_(Documentation about the admin panel can found at the Django site: https://docs.djangoproject.com/)_

## Adding "centers" from registered users belong to.


 <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/customization/centersTable.png" width="50%"/>

## Adding Users 
Users can be added using the [register form](https://github.com/BU-ISCIII/iSkyLIMS/wiki/Introduction). 
User must be linked to a working center, which has to be defined in the previous step.

## Groups definition
There are 2 main groups on iSkyLIMS:
* admin_iSkyLIMS
* wetlab_manager

The first one will be used to handle services on drylab and wetlab_manager will handle the run creation on wetlab.

 <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/customization/groupsTable.png" width="50%"/>

To assign users to a group, click on users 

 <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/customization/usersTable.png" width="40%"/>

Then click on the select user, and assign the groups that user must belong to.

## Customization of drylab  
Admin panel will allow us to customize :
* [Available services](https://github.com/BU-ISCIII/iSkyLIMS/wiki/Genomics-Unit-Sequencing) 
* [File extensions](https://github.com/BU-ISCIII/iSkyLIMS/wiki/Genomics-Unit-Sequencing) 
* [Platforms](https://github.com/BU-ISCIII/iSkyLIMS/wiki/Genomics-Unit-Sequencing)

  <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/customization/drylabCustomization.png" width="100%"/>

## Customization of tutorials (blog) 

  <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/customization/tutorialsCustomization.png" width="100%"/>

The iSkyLIMS contains (zinnia) blog package, to be used on 'tutorial' section. 
Click on the Wetlog --> categories, to define the categories blogs that will be used.
Then add your blog information, selecting "Entries" link. 

  <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/customization/tutorialsCustomization2.png" width="100%"/>

