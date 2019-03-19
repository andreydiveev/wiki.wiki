Install certbot (Ubuntu):

```bash
add-apt-repository ppa:certbot/certbot
apt update
apt install python-certbot-nginx -y
```

Request SSL-cert:

```bash
certbot --nginx -d example.com -d www.example.com
```

Simulating run for checks:

```bash
certbot renew --dry-run
```