Install:
```bash
apt install setfacl -y
```

Grant:
```bash
setfacl -R -m u:myuser:rwx /path/to/file/or/dir
```
Show:
```bash
getfacl /path/to/file/or/dir
```
