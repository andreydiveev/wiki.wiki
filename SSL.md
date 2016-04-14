Removing passphrase from private key:

    # openssl rsa -in server.key -out nopassword.key

Creating .pem

    # cat sitename_com.crt intermediate_pem_thawte_sslwebserver_ev_1.crt root_pem_thawte_sslwebserver_ev_1.crt > sitename.com.pem

Verify .pem

    # openssl verify sitename.com.pem