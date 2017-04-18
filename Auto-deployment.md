Vagrant:

    $ sudo apt-get install vagrant

Salt

    $ wget -O bootstrap-salt.sh https://bootstrap.saltstack.com
    $ sudo sh bootstrap-salt.sh

Docker

    # apt-get install apt-transport-https ca-certificates curl gnupg2 software-properties-common
    # curl -fsSL https://download.docker.com/linux/debian/gpg | apt-key add -
    # apt-get update
    # apt-get install docker-ce
    # apt-cache madison docker-ce
    # apt-get install docker-ce=17.03.1~ce-0~debian-jessie
    # docker run hello-world