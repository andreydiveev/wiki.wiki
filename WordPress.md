Nginx minimal config (with php7.0-fpm):

    server {
        server_name example.org www.example.org;
    
        root /var/www/example.org/web;
        index index.php;
    
        location / {
            try_files $uri $uri/ /index.php?$args;
        }
    
        location ~ \.php$ {
            include fastcgi_params;
            fastcgi_pass  unix:/run/php/php7.0-fpm.sock;
            fastcgi_index index.php;
            fastcgi_param SCRIPT_FILENAME $document_root/$fastcgi_script_name;
        }
    }

wp console. Create a new user:

    $ wp user create bob bob@example.com --role=author

wp console. Update an existing user.

    $ wp user update 123 --display_name=Mary --user_pass=marypass

