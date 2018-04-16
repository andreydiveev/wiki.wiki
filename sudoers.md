Add user to sudoers (/etc/sudoers):

    # Allow members of group sudo to execute any command
    %sudo   ALL=(ALL:ALL) ALL
    webmaster   ALL=NOPASSWD:ALL

