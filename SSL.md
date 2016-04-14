Removing passphrase from private key:

    # openssl rsa -in server.key -out nopassword.key

Creating .pem

    # cat sitename_com.crt intermediate_pem_thawte_sslwebserver_ev_1.crt root_pem_thawte_sslwebserver_ev_1.crt > sitename.com.pem
    # chmod 644 sitename.com.pem

Verify certificate

    # openssl verify sitename.com.pem

Verify intermediate certificate

    # openssl x509 -noout -text -in intermediate_pem_thawte_sslwebserver_ev_1.crt

Verify root and intermediate certificates

    # openssl verify -CAfile root_pem_thawte_sslwebserver_ev_1.crt  intermediate_pem_thawte_sslwebserver_ev_1.crt