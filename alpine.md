Update:
```sh
apk update
```

Install openssh-server:
```sh
apk add openssh
rc-service sshd start
rc-update add sshd
# vi /etc/ssh/sshd_config
# PermitRootLogin prohibit-password
# PasswordAuthentication no
rc-service sshd restart
rc-status | grep sshd
```

Install docker:
```sh
apk add docker
service docker start
rc-update add docker boot
apk add docker-compose
# docker ps
# docker compose ps
```

Install make:
```sh
apk add make
```

Install podman:
```sh
apk add iptables

apk add podman
apk add podman-compose

# // compose.yml
# x-podman:
#    in_pod: false
# services:
# ...
```