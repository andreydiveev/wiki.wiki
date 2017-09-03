SWAP enable:

    dd if=/dev/zero of=/mnt/swapfile bs=1M count=1024
    mkswap /mnt/swapfile
    chmod 600 /mnt/swapfile
    swapon /mnt/swapfile

SWAP disable:

    swapoff /mnt/swapfile

Show SWAP file:

    swapon -s

