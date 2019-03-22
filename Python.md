Python 2.7 on Ubuntu/Debian:

```bash
apt update
apt install build-essential checkinstall
apt install libreadline-gplv2-dev libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev

cd /usr/src
wget https://www.python.org/ftp/python/2.7.15/Python-2.7.15.tgz
tar xzf Python-2.7.15.tgz

cd Python-2.7.15
./configure --enable-optimizations
make altinstall
python2.7 -V
# Python 2.7.15
```

