Dump/restore:
```
Debian:
apt install -y mongo-tools

1. mongodump -d dbname -o dumpname -u username -p password
2. scp -r user@remote:~/location/of/dumpname ./
3. mongorestore -d dbname dumpname/dbname/ -u username -p password
```

Alpine:

```
apk update
apk add mongodb-tools
```