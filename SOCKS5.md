On local machine:

`-f` : go to background\
`-C` : compression\
`-2` : enforce protocol version 2\
`-q` : quiet mode\
`-T` : terminal\
`-n` : traffic redirect\
`-N` : do not call remote command\
`-D` : local port
```bash
ssh -C2qTnN -D 8123 user@remote-host
```

Chrome ext:

https://chrome.google.com/webstore/detail/proxy-helper/mnloefcpaepkpmhaoipjkpikbnkmbnic

Settings: `SOCKS5 localhost 8123`

---

Port forwarding:

`8080` : local port\
`3000` : destination port\
`-N` : not execute a remote command (no shell)\
`-L` : defines port-forwarding\
`-f` : go to blackground\
`user@remote-host` : proxy host\
`destination-host` : destination host

```
ssh -N user@remote-host -L 8080:destination-host:3000
```