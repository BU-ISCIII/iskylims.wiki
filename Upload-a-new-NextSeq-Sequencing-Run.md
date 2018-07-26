Within the wetlab section of iSkyLIMS, the wetlab manager has to click on the following link:
  <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/userGuideWetlab/wetlabRunPreparation/wetlabMenuUploadRunWetlabManager.png" width="60%"/> 


This feature is intended to be used by the _wetlab manager_ only. 

The process has three separate steps:

- First form ask for a sample_sheet file. This sample sheet should be configured in IEM (Illumina Experiment Manager)

  <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/userGuideWetlab/wetlabRunPreparation/wetlabFormUploadForm1.png" width="90%"/> 


-  Second form will display the information extracted from the sample sheet: 
    * **Run Name:** if Experiment Name field has been filled in IEM, and is present in the sample sheet, this text box will be pre-filled for you with this information. If somehow this is not correct, you can change it using this form. Be aware that for iSkyLIMS workflow to work properly Run Name **MUST match EXACTLY the Run Name configured in BaseSpace**. For instance Next_Seq_CNM_111 and NextSeq_CNM_111, will not match, or Nextseq_CNM_111 and NextSeq_CNM_111.

    * **Index Library Name:** Name for Index Library used. This library **MUST** be configured with the **same name in BaseSpace**, with concordant indexes and name indexes in the sample sheet. 
      > Most of the times libraries in IEM and BaseSpace are compatible, if this is not the case please contact us and we will provide a library configuration file for adding a custom one to your BaseSpace account. 

    * **Project information:** Here project information (User, Index Library and Library kit used) will be displayed for all the projects included in the sample sheet. Index Library will be pre-filled with the name present in the Assay field in the sample sheet. If different libraries are used for different projects, you will be able to change them in this form.

  <img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/userGuideWetlab/wetlabRunPreparation/wetlabFormUploadForm2.png" width="90%"/> 

**Special issues for NextSeq and BaseSpace**:

Sample sheet file **MUST** contain all the samples sequenced in one run. Consequently the relation is one sample sheet -> one run. Taking this into account:
* *Case Multiple Index Library in the same run*: when you configure a run with projects that use different Index Library you must configure different sample sheets in IEM with each Index library used and **merge** them into one valid sample sheet **before** uploading it into iSkyLIMS.
    
* *Special case Nextera XT*: Nextera XT index library is configure in IEM as a complete library kit with all 320 possible index in all sets of Nextera XT (A,B,C and D). As BaseSpace only is able to configure 96 index plates for NextSeq, this complete library is not configured in BaseSpace. In order to solve this problem, you need to process this sample sheet the same way as they were different Index Library, with different projects. 

    - Create different sample sheets in IEM, one per each Index library. Each one with a **different project Name**
    - Merge the sample sheets into one valid one with excell.
    - Upload the file into iSkyLIMS, and in the second form fix the Index Library Name with the correct one for each project.

-  If everything is correct third screen will display the BaseSpace files that you need to download and import into Prep tab in BaseSpace. If multiple projects with multiple Index Libraries were configured, multiple BaseSpace files will be available for download.
<img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/userGuideWetlab/wetlabRunPreparation/wetlabFormUploadForm3.png" width="90%"/> 