Networking

    $ mcedit /etc/sysconfig/network-scripts/ifcfg-eth0

/etc/sysconfig/network-scripts/ifcfg-eth0

    DEVICE=eth0  #Наименование интерфейса, это значение присваивается системой
    HWADDR=08:00:27:6c:e1:fc  #MAC-адрес, менять без необходимости не нужно
    TYPE=Ethernet  #Тип интерфейса
    UUID=e2f7b74a-ec49-4672-81cf-ff9c30d8ebdd  #Идентификационный номер интерфейса
    ONBOOT=yes  #Запускать интерфейс при загрузке
    NM_CONTROLLED=no #Контролируется ли интерфейс службой NetworkManager
    BOOTPROTO=none  #Не использовать DHCP
    IPADDR=192.168.1.99  #IP-адрес
    NETMASK=255.255.255.0  #Маска подсети
    GATEWAY=192.168.1.1  #Шлюз
    DNS1=192.168.1.1  #DNS-сервер
    IPV6INIT=no  #Отключение использования ipv6
    USERCTL=no  #Запрет обычному пользователю на управление сетевым интерфейсом

Open port

    $ iptables -I INPUT -p tcp --dport 80 -m state --state NEW -j ACCEPT
    $ service iptables save
    $ /etc/init.d/iptables restart

Install Zabbix Agent

    $ yum install http://repo.zabbix.com/zabbix/3.0/rhel/6/x86_64/zabbix-agent-3.0.1-1.el6.x86_64.rpm

Netinstall URL

   http://mirror.yandex.ru/centos/6.8/os/x86_64/images/install.img