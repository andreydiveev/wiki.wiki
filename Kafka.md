Publish via kcat:
```sh
echo '{"myfield":"myvalue"}' | kcat -b 127.0.0.1:9093 -t mytopic
```

Consume via kcat:
```sh
kcat -b 127.0.0.1:9093 -t mytopic -C
```
