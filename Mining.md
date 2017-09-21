Pool (CPU):

    sudo apt-get install libcurl4-openssl-dev libncurses5-dev pkg-config automake yasm
    git clone https://github.com/pooler/cpuminer.git
    cd cpuminer
    ./autogen.sh
    ./configure CFLAGS="-O3"
    make
    ./minerd -a scrypt -t 6 -s 4 -o stratum+tcp://ssvpool-ann.ddns.net:4010 -u Weblogin.WorkerName -p WorkerPassword

stratum 
https://github.com/tpruvot/yiimp/tree/next/stratum
dependencies:

    $ apt install libgmp3-dev libmysqlclient-dev libcurl4-openssl-dev pkg-config libidn11-dev librtmp-dev libssh2-1-dev libkrb5-dev libldap2-dev
  
