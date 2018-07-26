## Django admin user
To take all benefits of django admin system you must create a django administrator. Execute the following command to create admin user.
```bash
cd /srv/iSkyLIMS
source virtualenv/bin/activate
./manage.py createsuperuser
deactivate
```

Once user is created, open your web browser and type in url address : 
```Bash
http://<server_name/ip_address>/admin
```
_(Documentation about the admin panel can found at the Django site: https://docs.djangoproject.com/)_

## Adding "centers" from registered users belong to.


 <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/customization/centersTable.png" width="100%"/>

## Adding Users 
Users can be added using the [register form](https://github.com/BU-ISCIII/iSkyLIMS/wiki/Introduction). 
User must be linked to a working center, which has to be defined in the previous step.

## Groups definition
There are 2 main groups on iSkyLIMS:
* admin_iSkyLIMS
* wetlab_manager
The first one will be used to handle services on drylab and wetlab_manager will handle the run creation on wetlab.

 required groups 'Admin_iSkyLIMS' (==iSkyLIMS administrators, dealing with services requests in [DRYLAB](https://github.com/BU-ISCIII/iSkyLIMS/wiki/DRYLAB)) and 'WetlabManager' (group to which a manager of the [wetlab](https://github.com/BU-ISCIII/iSkyLIMS/wiki/WETLAB)is assigned to) can be created in:
 <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/customization/groupsTable.png" width="100%"/>

To assign a user to a group, in the admin panel, click on users, 
 <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/customization/usersTable.png" width="100%"/>
click on the concerned user, and select the appropiate groups


## Customization of drylab tables 
Pretty much like the former examples, the admin panel also allow the customization of:
* the [available services](https://github.com/BU-ISCIII/iSkyLIMS/wiki/Genomics-Unit-Sequencing) accessible by request through the [drylab](https://github.com/BU-ISCIII/iSkyLIMS/wiki/DRYLAB)section,
* the sequencing data [file extensions](https://github.com/BU-ISCIII/iSkyLIMS/wiki/Genomics-Unit-Sequencing) that we want our system to be aware off and
* the [platforms](https://github.com/BU-ISCIII/iSkyLIMS/wiki/Genomics-Unit-Sequencing)


  <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/customization/drylabCustomization.png" width="100%"/>

## Customization of the tutorials (blog facility) 

  <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/customization/tutorialsCustomization.png" width="100%"/>

The iSkyLIMS platform comports a blog package (zinnia) integrated as a support for an integrated 'tutorial'. In order to populate it, define through the **'categories' link** of the admin panel some that you would fancy to find as filtering criteria in the blog deployable column menus.

  <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/customization/tutorialsCustomization2.png" width="100%"/>

Then **entries can be created** through the 'Entries' link.


