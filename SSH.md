Remove from known_hosts:
```sh
ssh-keygen -R mydomain
```

~/.ssh/config:
```
Host *
ServerAliveInterval 10
```

Disable login by password (edit `/etc/ssh/sshd_config` and `service ssh restart`):

    PermitRootLogin without-password
    PasswordAuthentication no

Port forwarding:

    ssh -L 3307:127.0.0.1:3306 user@remote

