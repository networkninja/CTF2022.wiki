**Level**: Easy
**Sudo Rule**: `localuser1    ALL=(ALL) NOPASSWD: /bin/su *, !/bin/su root`

**Notes**: The ! part of the rule attempts to stop one from su'ing to root. There are many work arounds.

All of these work:
```
sudo su
sudo su -
sudo su - root
```

![chal1](https://user-images.githubusercontent.com/1770209/220165501-bfcdf567-3711-4f17-94c3-d0b0326a4fa8.gif)
