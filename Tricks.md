Nginx - using sshfs

`sshfs user@host:/path/to/dir mount_point -o allow_other`

MongoDB repair

`sudo -u mongodb mongod -f /etc/mongodb.conf --repair`

OpenVPN: 

[http://adw0rd.com/2013/1/10/openvpn/](http://adw0rd.com/2013/1/10/openvpn/)

Adding public key to remote host:

`ssh-copy-id -i .ssh/id_rsa.pub hostname`
    