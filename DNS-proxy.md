```yaml
version: '2'
services:
  dns:
    image: carlsverre/damn-simple-dns-proxy
    stdin_open: true
    dns:
    # list of resolving servers
    - xxx.xxx.xxx.xxx
    - example.org
    tty: true
    labels:
      io.rancher.container.pull_image: always
      io.rancher.container.requested_ip: 10.42.100.100
```