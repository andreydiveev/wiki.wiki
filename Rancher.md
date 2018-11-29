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

