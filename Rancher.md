Install:

    docker run -d --restart=unless-stopped --name=rancher-server rancher/server

Add host:

    apt update
    apt install curl
    curl https://releases.rancher.com/install-docker/17.12.sh | sh

Env vars (at .bashrc):

    export RANCHER_ACCESS_KEY=""
    export RANCHER_SECRET_KEY=""
    export RANCHER_URL=""

One-line web-server:

    version: '2'
    services:
      php-fpm:
        image: php:7.1
        command:
        - php
        - -S
        - 0.0.0.0:8091
        - /etc/issue

Rancher Active Proxy:
* Add catalog in /admin/settings:
  - Name: rancher-active-proxy
  - URL: https://github.com/adi90x/rancher-active-proxy.git
