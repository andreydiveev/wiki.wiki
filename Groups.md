Add user to group:

    # usermod -aG groupname username

Remove user from group:

    # gpasswd -d username groupname

Set primary group:

    # usermod -g groupname username

Group permissions for directory (e.g. 'www'):

    # chmod g+rwxs www

