Bin to Hex:
```
xxd -p gpg-private-key.asc > gpg-private-key.asc.hex
```

Hex to Bin:
```
xxd -r -p gpg-private-key.asc.hex > gpg-private-key.asc
```

Gen key:
```
gpg --gen-key
```
