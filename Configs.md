**********************************
phpMyAdmin
**********************************

    upstream php-fpm {
        server unix:/var/run/php5-fpm.sock;
    }
    
    server {
    
        listen 8000;
        root /var/www/phpmyadmin;
        index index.php;
    
        location ~* \.(ico|css|js)(\?[0-9]+)?$ {
                expires max;
                log_not_found off;
        }
    
        location ~ \.php$ {
            try_files $uri =404;
            fastcgi_split_path_info ^(.+\.php)(/.+)$;
            fastcgi_pass php-fpm;
            fastcgi_index index.php;
            include fastcgi_params;
        }
    }

MySQL Sheduler (/etc/mysql/my.cnf)

    event_scheduler=on