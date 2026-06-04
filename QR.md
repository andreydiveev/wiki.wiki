QR-code console generator:
```
sudo apt install -y qrencode
```

Generate QR-code from console:
```
qrencode -t ANSIUTF8 "mytext"
```

Read from input and generate:
```
read -r i && qrencode -t ANSIUTF8 $i
```
