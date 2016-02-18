    # apt-get install cmake libncurses5-dev libevent-dev libjudy-dev curl libcurl3 libcurl3-dev php5-curl

    # apt-get source mysql-server-5.5
    # cd mysql-5.5-5.5.47/
    # cmake .
    # make
    # make install

    # cd ../
    # git clone 'https://github.com/tony2001/pinba_engine'
    # cd pinba_engine/
    # ./buildconf.sh

    # ./configure --with-mysql='/var/tmp/mysql-5.5-5.5.47' --with-judy --with-event --libdir='/usr/lib/mysql/plugin/'
    # make
    # make install

    # mysql --execute="INSTALL PLUGIN pinba SONAME 'libpinba_engine.so';" --user=root -p
    # mysql --execute="CREATE DATABASE pinba DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_unicode_ci;" --user=root -p
    # mysql --user=root -p 'pinba' < 'default_tables.sql'
    # mysql --user=root -p --execute="grant all on pinba.* to pinba@localhost identified by 'password'" -p

    # touch /etc/mysql/conf.d/pinba.cnf
    # mcedit /etc/mysql/conf.d/pinba.cnf

pinba.conf

    pinba_port = 30002
    pinba_address = 127.0.0.1
    pinba_stats_gathering_period = 10000
    pinba_stats_history = 900
    pinba_temp_pool_size = 10000
    pinba_request_pool_size = 10000

Restarting MySQL:

    # service mysql restart

Intaro Pinboard:

    # cd ~/
    # curl -sS https://getcomposer.org/installer | php
    # cd /var/www/
    # git clone git://github.com/intaro/pinboard.git
    # php ~/composer.phar install

/var/www/pinboard/config/parameters.yml

    db:
        host: 127.0.0.1
        name: pinba
        user: pinba
        pass: password

Next:

    # ./console migrations:migrate
    # ./console register-crontab

    
Link:

    https://prudnitskiy.pro/2015/11/26/pinba/