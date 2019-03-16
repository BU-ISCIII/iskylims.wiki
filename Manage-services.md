When drylab Manager logged in iSkyLIMS, he will see a list of the services that are not completed and the proposal delivery time. It is the same information that a normal user can see, but the difference is on the top menu.

<img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/userGuideDrylab/drylab_manager_main_menu.png" width="60%"/>


This feature is only accessible by investigators **within the iSkyLIMS Administration Group**. It provides them with two possible ways to manage the requested services:

<img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/userGuideDrylab/drylabServiceRequest/drylabMenuManageServices.png" width="80%"/>

### Search service
This functionality allows a researcher to look up a service. As customary, a folder offers a series of filters that perform an intersection (logical AND) to locate the desired service.
As an example of the information provided by the service, let’s try service number SRVCNM001

<img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/userGuideDrylab/drylabServiceRequest/drylabManageServicesSearchServiceQueryForm.png" width="100%"/>


<br>The information related to the former service is the following:

<img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/userGuideDrylab/drylabServiceRequest/drylabManageServicesProvidedInfo.png" width="100%"/>

* Service requested information: data related to admission, state and dates concerning the resolution delivery.
* A reminder of the selected requested services within this service request (id).
* Projects related to this service requested
* Notes included in the service request
* Administrative information concerning the resolution
* Resolution Delivery information

Finally, the administrator is offered two choices (allowed actions):
1. If everything is OK, the administrator can move the request forward to the next stage (recorded -> queued -> in progress). In this present case, since the request is “in progress”, we could just make the delivery (add delivery)
1. At any stage, changes in the request may force changes in the previous resolution. Clicking on “add resolution” will allow to relaunch the process (to re-queue the request) to take into account the new requirements.


The following is the form to produce the (new) resolution.  The investigator will receive the information by email.
<img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/userGuideDrylab/drylabServiceRequest/drylabManageServicesResolutionForm.png" width="100%"/>

Evolutions from stage to stage will also be communicated by email to the researcher.

### Pending services
Similar to the previous service, pending services offers a summary table collecting the list of pending services by state (recorded queued, in-progress ). It also offers an (exportable) graphical view as a pie chart.

<img src="https://github.com/BU-ISCIII/iSkyLIMS/blob/master/img/userGuideDrylab/drylabServiceRequest/drylabManageServicesPendingServicesProvidedInfo.png" width="100%"/>
