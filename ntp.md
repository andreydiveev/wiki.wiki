Sync system time:
```
sudo ntpd -qg; sudo hwclock -w
```

Set system time:
```
date +%Y%m%d -s "20081128"
date +%T -s "10:13:13"
```