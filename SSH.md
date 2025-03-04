Show public key:
```sh
ssh-keygen -y -f id_rsa
```

Add to known_hosts:
```sh
ssh-keyscan -H your.server.com >> ~/.ssh/known_hosts
```

Install server:
```sh
apt install openssh-server
systemctl enable ssh
ufw allow ssh
```

Agent forwarding:
```sh
ssh -A user@host
```

Show loaded keys:
```sh
ssh-add -l
```

Add key to agent:
```sh
ssh-add ~/.ssh/id_rsa
```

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

`3307` : local port\
`3306` : destination port\
`-N` : not execute a remote command (no shell)\
`-L` : defines port-forwarding\
`-f` : go to blackground\
`user@remote` : proxy host\
`127.0.0.1` : destination host

```
ssh -N user@remote -L 3307:127.0.0.1:3306
```
