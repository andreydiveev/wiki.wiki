Server:

    apt-get install openvpn
    cd /etc/openvpn/ && make-cadir easy-rsa
    cd /etc/openvpn/easy-rsa
    ln -s openssl-1.0.0.cnf openssl.cnf
    source ./vars
    ./clean-all
    ./build-ca
    ./build-key-server server
    ./build-key client1
    ./build-dh
    cd /etc/openvpn/easy-rsa/keys
    cp ca.crt ca.key dh2048.pem server.crt server.key /etc/openvpn

Client:

    

