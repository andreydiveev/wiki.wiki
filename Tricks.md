Nginx - using sshfs

`sshfs user@host:/path/to/dir mount_point -o allow_other`

MongoDB repair

`sudo -u mongodb mongod -f /etc/mongodb.conf --repair`

OpenVPN: 

[http://adw0rd.com/2013/1/10/openvpn/](http://adw0rd.com/2013/1/10/openvpn/)

Adding public key to remote host:

`ssh-copy-id -i .ssh/id_rsa.pub hostname`
    
Memcached. External connections

`# memcached -u nobody -d [-l 10.10.0.0]-m 128 -p61211`

Sticky Bit

`# chmod +t /tmp`

Tar extract

    $ tar zxf archive.tar.gz
    $ tar jxf archive.tar.bz2

Tar create

    $ tar -zcvf file.tar.gz /full/path
    $ tar -jcvf file.tar.bz2 /full/path 


SSH2 Wrapper from PECL (Not tested)

    https://extremeshok.com/5280/ubuntu-debian-install-php-ssh2-php-ssh-extension/