Show user processes:

    # ps -u username

Show user limits:

    # ulimit -a

Permanent limits (/etc/security/limits.conf)

    user1           soft    nofile  2048
    user1           hard    nofile  4096

Limits:

    # cat /etc/security/limits.conf

