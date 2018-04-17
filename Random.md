Generate random HEX string:

    # xxd -l 16 -p /dev/urandom

Base58:

    head /dev/urandom | tr -dc 123456789abcdefghijkmnopqrstuvwxyzABCDEFGHJKLMNPQRSTUVWXYZ | head -c 40 ; echo ''

Generate random string:

    # head /dev/urandom | tr -dc A-Za-z0-9 | head -c 13 ; echo ''


