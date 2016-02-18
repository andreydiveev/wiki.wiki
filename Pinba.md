    # apt-get install cmake libncurses5-dev libevent-dev libjudy-dev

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

    https://prudnitskiy.pro/2015/11/26/pinba/