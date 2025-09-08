Update:
```sh
apk update
```

Install podman:
```sh
apk add podman
```

Install make:
```sh
apk add make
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