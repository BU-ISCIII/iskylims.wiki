So far all the files and directories have been created with root. 

To avoid permission issues when executing iSkyLIMS we need to change the owner of files to **django** user.

Setting the needed permissions:
```Bash
## Changes permisions to allow django user to be owner of the folder
chown -R django /srv/iSkyLIMS
chgrp -R bioinfo  /srv/iSkyLIMS
find /srv/iSkyLIMS -type d -exec chmod 2775 {} \;
```

---

NOTE: iSkyLIMS needs to execute schedule jobs using crontab. 

For security reason, it is not recommended to use apache user to execute the schedule job. Instead, django user will be used to execute the user crontab. 

The actions done on crontab requires to have a write access under the iSkyLIMs directory to save run files. For that reason iSyLIMS directory must have write granted for django user to save the necessary files.

---
