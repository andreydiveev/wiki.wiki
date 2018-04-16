Generate random HEX string:

    # xxd -l 16 -p /dev/urandom

Generate random string:

    # head /dev/urandom | tr -dc A-Za-z0-9 | head -c 13 ; echo ''

