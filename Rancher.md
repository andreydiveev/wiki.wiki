Install ([setup swap](https://github.com/andreydiveev/wiki/wiki/SWAP)):

    docker run \
        --restart=unless-stopped \
        --name=rancher-server \
        -l rap.host=admin.foo.com \
        -l rap.port=8080 \
        -l rap.le_host=admin.foo.com \
        -l rap.le_email=foo@bar.com \
        -l io.rancher.container.pull_image=always \
        -v /opt/rancher-mysql:/var/lib/mysql \
        -d -p 8080:8080 rancher/server

Install (Warning! No LE, No external MySQL!):

    docker run -d --restart=unless-stopped --name=rancher-server rancher/server

Start with Let's Encrypt (RancherActiveProxy):

    docker run -d --restart=unless-stopped -p 8080:8080 --name=rancher-server -l rap.host=admin.foo.com -l rap.port=8080 -l rap.le_host=admin.foo.com -l rap.le_email=foo@bar.com -l io.rancher.container.pull_image=always rancher/server

**Start with external MySQL as a volume (directory):**

    docker run -d --restart=unless-stopped --name=rancher-server -v /opt/rancher-mysql:/var/lib/mysql rancher/server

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
