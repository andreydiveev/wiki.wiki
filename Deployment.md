DEPLOYMENT:

*****************************

Initial /etc/apt/sources.list

    # deb http://mirror.yandex.ru/debian wheezy main
    deb http://mirror.yandex.ru/debian wheezy main
    deb-src http://mirror.yandex.ru/debian wheezy main
    deb http://security.debian.org/ wheezy/updates main
    deb-src http://security.debian.org/ wheezy/updates main
    # wheezy-updates, previously known as 'volatile'
    deb http://mirror.yandex.ru/debian wheezy-updates main
    deb-src http://mirror.yandex.ru/debian wheezy-updates main

-----------------------------

    # apt-get update
    # apt-get dist-upgrade
    # apt-get install mysql-server mysql-client
    # apt-get install php5-mysql
    # apt-get install php5-dev libmemcache-dev
    # apt-get install php-pear
    # apt-get install nginx php5-cli php5-common sqlite php5-sqlite php5-cgi php5-fpm fcgiwrap mysql-server php5-mysql php5-curl php5-gd memcached php5-memcached siege
    # apt-get install mc
    # update-alternatives --config editor
    # apt-get install make
    # apt-get install git
    # apt-get install sshfs
    # apt-get install htop
    # apt-get install phpmyadmin
    # mkdir /var/www
    # ln -s /usr/share/phpmyadmin/ /var/www/phpmyadmin

********************************

GitHub

    # echo # meet2.me >> README.md
    # git init
    # git add README.md
    # git commit -m "first commit"
    # git remote add origin git@github.com:andreydiveev/meet2.me.git
    # git push -u origin master
    # git clone git@github.com:yiisoft/yii.git yii

********************************

MySQL

    Comment line in /etc/mysql/my.cnf 
    # bind 127.0.0.1

    GRANT ALL PRIVILEGES ON database.* TO username@"%" IDENTIFIED BY 'password' WITH GRANT OPTION;


********************************

Memcached

    # apt-get install memcached php5-memcache
    # pecl download memcache
    # tar xzvf memcache-2.2.7.tgz
    # cd memcache-2.2.7/
    # phpize && ./configure --enable-memcache && make
    # cp modules/memcache.so /usr/lib/php5/20100525
    # echo 'extension=memcache.so' >> /etc/php5/fpm/php.ini
    # service php5-fpm restart

*****************************************

Zabbix 2.2 for Debian 7:

    # wget http://repo.zabbix.com/zabbix/2.2/debian/pool/main/z/zabbix-release/zabbix-release_2.2-1+wheezy_all.deb
    # dpkg -i zabbix-release_2.2-1+wheezy_all.deb
    # apt-get update
    # apt-get install zabbix-server-mysql zabbix-frontend-php zabbix-agent
    
    # mcedit /etc/zabbix/zabbix_agent.conf
    Server=10.0.0.5
    ServerActive=10.0.0.5