Run a script at sturtup

    # chkconfig --level 345 zabbix-agent on

Networking

    $ mcedit /etc/sysconfig/network-scripts/ifcfg-eth0

/etc/sysconfig/network-scripts/ifcfg-eth0

    DEVICE="eth0"
    HWADDR="08:00:27:6c:e1:fc"
    TYPE="Ethernet"
    UUID="e2f7b74a-ec49-4672-81cf-ff9c30d8ebdd"
    ONBOOT="yes"
    NM_CONTROLLED="no"
    BOOTPROTO="none"
    IPADDR="192.168.1.99"
    NETMASK="255.255.255.0"
    GATEWAY='192.168.1.1"
    DNS1="192.168.1.1"
    DNS2="192.168.1.2"
    DNS3="192.168.1.3"
    IPV6INIT="no"
    USERCTL="no"

/etc/resolv.conf

    nameserver 192.168.1.1
    nameserver 192.168.1.2
    nameserver 192.168.1.3

Networking. Restart

    $ service network restart

Open port

    $ iptables -I INPUT -p tcp --dport 80 -m state --state NEW -j ACCEPT
    $ service iptables save
    $ /etc/init.d/iptables restart

Install Zabbix Agent

    $ yum install http://repo.zabbix.com/zabbix/3.0/rhel/6/x86_64/zabbix-agent-3.0.1-1.el6.x86_64.rpm

Netinstall URL

   http://mirror.yandex.ru/centos/6.8/os/x86_64/images/install.img