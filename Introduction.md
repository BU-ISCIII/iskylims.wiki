## Objectives
The main objectives defined for iSkyLIMS are the following:
* Development of a web platform to collect the data and samples management in the Genomics Unit
* Samples identification and tracking
* Storage in a database of runs-and-projects quality information, together with their associations with users.
* Rendering of statistics on runs, projects, samples, users and sequencing kits.
 
### Authorized users
User must be login to access iSkyLIMS. Once user is login different menu options are available according to the group that user belongs to. 
Three different groups are defined on iSkyLIMS:
* No group
* WetlabManager
* Admin_iSkyLIMS 

When user is created, by default he belongs to "No group". Under this role user can :
* request a service (on drylab) 
* check about their projects (on wetlab)

When user belongs to "WetlabManager" group then, user can create new "runs" and get access to statistics information.

For users belong to "Admin_iSkyLIMS" group, they will manage the requested services.

---

IMPORTANT NOTE.-

The group ("WetlabManager") can be renamed to any other name that fix better in your organization. 
But it must be the same as it is defined on the configuration file : 
- iSkyLIMS_wetlab/wetlab_config.py  (WETLAB_MANAGER = "your_Wetlab_Manager_name") 

In the next release the same flexibility will be added for drylab, but for now it is fixed string to "Admin_iSkyLIMS"

---
  
### Main elements of the initial page
Type <iSkyLIMS_IP or iSkyLIMS_server_name> on your browser URL to reach iSkyLIMS

The iSkyLIMS page will appear:

 <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/userGuideIntroduction/introductionLanding.png" width="100%"/>


Let’s describe the main components of this page:
### Header
  <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/userGuideIntroduction/introductionHeader.png" width="100%"/>

The header features several drop-down menus of interest.
* iSkyLIMS logo:  To return to iSkyLIMS main page.
* HOME: To return to home page
* ABOUT US: Background information about the project itself and the Bioinformatics Unit of the ISCIII.
* TUTORIALS: iSkyLIMS user guide, in form of blog entries.
* FAQS: Frequently Asked Questions.
* REGISTER: Form to register iSkyLIMS users.
 <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/userGuideIntroduction/introductionRegister.png" width="100%"/>
 

* CONTACT: contact information for Wetlab and Drylab. Including an email form. 
 <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/userGuideIntroduction/introductionContact.png" width="100%"/>
 

### Body
Access links to WETLAB and DRYLAB .
 
 <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/userGuideIntroduction/introductionBody.png" width="100%"/>
 

### Footer
In the lower part of the page, users will find links allowing them to:
 <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/userGuideIntroduction/introductionFooter.png" width="100%"/>
 

* Visit the ISCIII home page
* Write mails to development team
* Visit our twitter
* Visit our git-hub
* Access contact information
* Access the tutorials
* Sitemap with direct links
 


 
