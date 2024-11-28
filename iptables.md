Show rules:
```sh
# NAT
sudo iptables -t nat -L -n

# Packet filtering
sudo iptables -L -n
```

Save rules:
```sh
# install iptables-persistent
sudo apt install iptables-persistent

# save current rules
sudo sh -c 'iptables-save > /etc/iptables/rules.v4'
```
