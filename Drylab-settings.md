## Define Services
Before starting using Drylab you need to define the three main type of services:
- SERVICE REQUEST
- COUNSELING REQUEST
- INFRASTRUCTURE REQUEST
---

Note.- Use the Django admin utility to create the new services 

<img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/userGuideDrylab/admin_menu_create_services.png" width="60%"/>

---

**Creating "SERVICE REQUEST" services**

Write "http://localhost/admin/iSkyLIMS_drylab/" in your web browser, and click "Add" on AvailableServices.

In the text field form write "Genomic Data Analysis", and save it.

<img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/userGuideDrylab/create_genomic_data_analysis_service.png" width="60%"/>

Once it is create you can define your own sub-services that depends on this by selecting it in the "Parent" choice field.

**Creating "COUNSELING REQUEST" services**

In the text field form write "Bioinformatics consulting and training", and save it.

<img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/userGuideDrylab/create_bioinformatics_consulting_service.png" width="60%"/>

Once it is create you can define your own sub-services that depends on this by selecting it in the "Parent" choice field.

**Creating "INFRASTRUCTURE REQUEST" services**

In the text field form write "User support", and save it.

<img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/userGuideDrylab/create_user_support_service.png" width="60%"/>

Once it is create you can define your own sub-services that depends on this by selecting it in the "Parent" choice field.


---

**IMPORTANT **. The three main services "Genomic Data Analysis", "Bioinformatics consulting and training" and "User support", must named exactly as they are. 

---

## Define the file extensions


## Define Platforms

## Define Sequencer machines


## Define Samba connection

## Customization of drylab  
Admin panel will allow us to customize :
* [Available services](https://github.com/BU-ISCIII/iSkyLIMS/wiki/Genomics-Unit-Sequencing) 
* [File extensions](https://github.com/BU-ISCIII/iSkyLIMS/wiki/Genomics-Unit-Sequencing) 
* [Platforms](https://github.com/BU-ISCIII/iSkyLIMS/wiki/Genomics-Unit-Sequencing)

  <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/customization/drylabCustomization.png" width="100%"/>

ofigure New tables to load values for :  
Platform, machines