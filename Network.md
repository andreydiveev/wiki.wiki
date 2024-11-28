Check traffic on if and port:
```sh
tcpdump -i eth0 port 80
```

Disable ipv6:
```sh
sysctl -w net.ipv6.conf.all.disable_ipv6=1
sysctl -w net.ipv6.conf.default.disable_ipv6=1
sysctl -p
```

/etc/netplan/01-netcfg.yaml
```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp1:
     addresses:
       - 9.0.0.9/24
       - 10.0.0.10/24
     # gateway unset, since we configure routes below
     #gateway4: 9.0.0.1
     #gateway4: 10.0.0.1
     routes:
       - to: 0.0.0.0/0
         via: 9.0.0.1
         metric: 100
       - to: 0.0.0.0/0
         via: 10.0.0.1
         metric: 100
     nameservers:
         addresses: [aaa.aaa.aaa.1, aaa.aaa.aaa.2]
```