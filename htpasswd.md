Generate random password and store to `.htpasswd`:
```sh
sh -c "openssl rand -base64 12 | htpasswd -i -c .htpasswd admin"
```