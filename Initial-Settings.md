## Define Django admin user
To take all benefits of django admin system you must create a django administrator. Execute the following commands to create admin user.
```bash
cd /srv/iSkyLIMS
source virtualenv/bin/activate
./manage.py createsuperuser
```

Once user is created, open your web browser and type in the URL or IP address : 
```Bash
http://<server_name/ip_address>/admin
```
Once that you are login into the admin page the following activities have to be done:
- Define all possible centers
- Define users
- Define iSkyLIMS groups
- Set user to the right group

### Define "Centers" from registered users belong to.
<img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/customization/centersTable.png" width="60%"/>

Click on the "Add" link to fill the information for each Center that are in your organization

### Define Users
<img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/customization/usersTable.png" width="40%"/>

Click on the " User Add" link to fill the user information 
User must be linked to a working center, defined in the previous step.

### Define iSkyLIMS groups
There are 2 main groups on iSkyLIMS:
* Admin_iSkyLIMS
* WetlabManager

The first one will be used to handle services on drylab and WetlabManager will handle the run creation on wetlab and Statistics and Reports.

 <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/customization/groupsTable.png" width="60%"/>

---

IMPORTANT NOTE.-

The group ("WetlabManager") can be renamed to any other name that fix better in your organization. 
But it must be the same as it is defined on the configuration file : 
- iSkyLIMS_wetlab/wetlab_config.py  (WETLAB_MANAGER = "your_Wetlab_Manager_name") 

In the next release the same flexibility will be added for drylab, but for now it is fixed string to "Admin_iSkyLIMS"

---

### Set user to the right group
Define at least one user to have privileges as "WetlabManager" and for "Admin_iSkyLIMS". 

To assign users to a group, click on users and move these groups from available to chosen groups.

 <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/customization/set_permission_group.png" width="60%"/>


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

