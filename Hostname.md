Check:
```shell
hostname
hostname -f
hostnamectl
```

Set a new hostname:
```shell
sudo hostnamectl set-hostname myhost
sudo reboot
```

Set a new hostname (alternative):
```shell
sudo nano /etc/hosts
sudo reboot
```

Update /etc/hosts (optional):
```shell
sudo nano /etc/hosts
```
