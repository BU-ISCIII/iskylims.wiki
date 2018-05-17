Setting the needed permissions:
```Bash
## Changes permisions to allow django user to be owner of the folder
chown -R django /srv/iSkyLIMS
chgrp -R bioinfo  /srv/iSkyLIMS
find /srv/iSkyLIMS -type d -exec chmod 2775 {} \;
```

NOTE: This may not be necessary if all installation has been made with root and only users running processes are apache and root. This should be tested in preproduction.
