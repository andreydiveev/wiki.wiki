Install:
```sh
sudo apt update && \
sudo apt install -y software-properties-common apt-transport-https wget && \
wget -q -O- http://www.webmin.com/jcameron-key.asc | sudo apt-key add - && \
sudo sh -c 'echo "deb http://download.webmin.com/download/repository sarge contrib" > /etc/apt/sources.list.d/webmin.list' && \
sudo apt update && \
sudo apt install -y webmin
```

UFW:
```sh
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 10000/tcp
sudo ufw enable
sudo ufw status verbose
```

Fail2ban:
```sh
# ...
```
