netdata:
```
apt -qq update && apt install -y ca-certificates &&
bash <(wget -O - https://my-netdata.io/kickstart.sh) --dont-wait
```

/etc/netdata/netdata.conf:
```
[web]
    bind to = 10.42.0.1
```