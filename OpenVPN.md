Server:

    apt-get install openvpn ufw
    cd /etc/openvpn/ && make-cadir easy-rsa
    cd /etc/openvpn/easy-rsa
    ln -s openssl-1.0.0.cnf openssl.cnf
    source ./vars
    ./clean-all
    ./build-ca
    ./build-key-server server
    ./build-key client
    ./build-dh
    cd /etc/openvpn/easy-rsa/keys
    cp ca.crt ca.key dh2048.pem server.crt server.key /etc/openvpn
    gunzip -c /usr/share/doc/openvpn/examples/sample-config-files/server.conf.gz >/etc/openvpn/server.conf
    sed -i "s/dh dh1024.pem/dh dh2048.pem/g" /etc/openvpn/server.conf
    /etc/init.d/openvpn restart
    ufw allow 22/tcp
    ufw allow 22/udp
    ufw allow 1194/tcp
    ufw allow 1194/udp
    ufw enable
    reboot

Client:

    apt-get install openvpn
    cd /etc/openvpn/
    scp server:/etc/openvpn/easy-rsa/keys/client.crt .
    scp server:/etc/openvpn/easy-rsa/keys/ca.crt .
    scp server:/etc/openvpn/easy-rsa/keys/client.key .
    cp /usr/share/doc/openvpn/examples/sample-config-files/client.conf .
    sed -i "s/my-server-1/vpn.example.com/g" client.conf
    reboot

