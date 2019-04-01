### Python virtual environment installation
Create a virtual environment to execute iSkyLIMS.

**For CentOS**:
```Bash
cd /opt/python/3.6.4/bin
./pip3 install virtualenv 
```
**For Ubuntu**:
```Bash
pip3 install virtualenv 
```

Once the virtual environment software is installed you need to activate it.

**For CentOS**:
```Bash
cd /srv/iSkyLIMS
/opt/python/3.6.4/bin/virtualenv --python=/opt/python/3.6.4/bin/python3.6 virtualenv
```
**For Ubuntu**:
```Bash
cd /srv/iSkyLIMS
virtualenv --python=/usr/bin/python3 virtualenv
```
### Packets installation on Virtual environment
To step into Python virtual environment, type:
```Bash
source virtualenv/bin/activate
```

_Install the required python packets executing the file which contains the packet list to be installed by typing:_
```Bash
pip install -r conf/pythonPackagesRequired.txt
deactivate
```
