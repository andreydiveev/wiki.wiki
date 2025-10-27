One-line web server:
```sh
echo -e "HTTP/1.1 200 OK\r\nContent-Length: 13\r\n\r\nHello, World!" | nc -l -p 8080
```
