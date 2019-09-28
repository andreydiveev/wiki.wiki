```yaml
version: '2'
services:
  dns:
    image: carlsverre/damn-simple-dns-proxy
    stdin_open: true
    dns:
    # replace to actual ip
    - xxx.xxx.xxx.xxx
    tty: true
    labels:
      io.rancher.container.pull_image: always
      io.rancher.container.requested_ip: 10.42.100.100
```