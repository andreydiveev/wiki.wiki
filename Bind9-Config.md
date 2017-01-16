/etc/bind/zones/sollers.me

    $TTL 2m
    $ORIGIN sollers.me.
    
    @               IN      SOA     ns1.sollers.me  root (
                    2016051200      ; serial number
                    2m              ; refresh
                    1m              ; update retry
                    1d6h            ; expiry
                    12h             ; minimum
                    )
    
                    IN      NS      ns1.sollers.me.
                    IN      NS      ns2.sollers.me.
    
    ns1             IN      A       95.213.243.35
    ns2             IN      A       95.213.243.39
    
    @               IN      A       95.213.243.35