Delegate the domain name (wwwizer.com/naked-domain-redirect):

    @   A     174.129.25.170
    www CNAME proxy.heroku.com

Install macOS:

    brew install heroku/brew/heroku

Install Debian/Ubuntu:

    wget -qO- https://cli-assets.heroku.com/install-ubuntu.sh | sh

Create app:

    cd myapp
    heroku create
    git push heroku master

Setup nginx webroot:

    composer require --dev heroku/heroku-buildpack-php

... in `myapp/Procfile`:

    web: vendor/bin/heroku-php-nginx -C nginx_app.conf public/

Git push via ssh-keys:

    heroku keys:add
    git remote add heroku git@heroku.com:polar-lake-50525.git
    git push heroku master

Config ssh (~/.ssh/config):

    Host heroku.com
      HostName heroku.com
      IdentityFile ~/.ssh/id_rsa
      IdentitiesOnly yes

Lumen nginx_app.conf:

    location / {
        try_files $uri @rewriteapp;
    }
    
    location @rewriteapp {
        rewrite ^(.*)$ /index.php$1 last;
    }

Run command on remote app from local:

    # heroku run php artisan migrate --app my-app-name-12345

