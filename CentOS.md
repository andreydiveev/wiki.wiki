Open port

    $ iptables -I INPUT -p tcp --dport 80 -m state --state NEW -j ACCEPT
    $ service iptables save
    $ /etc/init.d/iptables restart