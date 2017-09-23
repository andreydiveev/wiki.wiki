Disable root login by password:

    # mcedit /etc/ssh/sshd_config
    ...
    PermitRootLogin without-password
    ...
    # service ssh restart

