Update:
```sh
apk update
```

Install podman:
```sh
apk add podman
```

Install build-essential:
```sh
apk add build-base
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