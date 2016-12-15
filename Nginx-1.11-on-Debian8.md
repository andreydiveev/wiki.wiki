    wget http://nginx.org/keys/nginx_signing.key
    sudo apt-key add nginx_signing.key
    sudo echo "deb http://nginx.org/packages/mainline/debian/ $(lsb_release -sc) nginx" >> /etc/apt/sources.list.d/nginx.list
    sudo echo "deb-src http://nginx.org/packages/mainline/debian/ $(lsb_release -sc) nginx" >>         /etc/apt/sources.list.d/nginx.list
    sudo apt-get remove -y nginx-common
    sudo apt-get update
    sudo apt-get install -y nginx