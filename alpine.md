Update:
```sh
apk update
```

Install podman:
```sh
apk add podman
```

Install openssh-server:
```sh
apk add openssh
rc-service sshd start
rc-update add sshd
# vi /etc/ssh/sshd_config
rc-service sshd restart
rc-status | grep sshd
```