server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;

    root /var/www/app/public;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php7.3-fpm.sock;
        # fastcgi_pass 127.0.0.1:9000;
    }
}
