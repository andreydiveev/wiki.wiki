Fix oldstable:
```
apt-get --allow-releaseinfo-change update
```

Clear cache:
```
rm -rf /var/lib/apt/lists/* \
&& rm -rf /tmp/*
```