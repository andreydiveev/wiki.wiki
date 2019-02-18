Nginx config (min):

    server {
        listen 80;
        root   /var/www/mysite/web;
        index index.html index.php;
     
        charset utf-8;
    
        location / {
            index  index.html index.php;
            try_files $uri $uri/ /index.php?$args;
        }

        location ~ ^/(protected|framework|themes/\w+/views) {
            deny  all;
        }     

        location ~ \.php {
            fastcgi_split_path_info  ^(.+\.php)(.*)$;
    
            set $fsn /index.php;
            if (-f $document_root$fastcgi_script_name){
                set $fsn $fastcgi_script_name;
            }
    
            fastcgi_pass   unix:/run/php/php7.0-fpm.sock;
            include fastcgi_params;
            fastcgi_param  SCRIPT_FILENAME  $document_root$fsn;
    
            # PATH_INFO и PATH_TRANSLATED могут быть опущены, но стандарт RFC 3875 определяет для CGI
            fastcgi_param  PATH_INFO        $fastcgi_path_info;
            fastcgi_param  PATH_TRANSLATED  $document_root$fsn;
        }
    
        # не позволять nginx отдавать файлы, начинающиеся с точки (.htaccess, .svn, .git и прочие)
        location ~ /\. {
            deny all;
            access_log off;
            log_not_found off;
        }
    }

