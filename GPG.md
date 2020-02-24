Hex to Bin:
```
xxd -r -p gpg-private-key.asc.hex > gpg-private-key.asc
```

Bin to Hex:
```
xxd -p gpg-private-key.asc > gpg-private-key.asc.hex
```

Gen key:
```
gpg --full-gen-key
```

Export key to file:
```
gpg --export-secret-keys "EMAIL_HERE" > gpg-private-key.asc
```

Import key from file:
```
gpg --import gpg-private-key.asc
```

Derive key:
```
gpg --armor --export "EMAIL_HERE" > KEY.gpg
```

List keys:
```
gpg --list-keys
```

Delete private key:
```
gpg --delete-secret-keys "USERNAME_HERE"
```

Delete key from keyring:
```
gpg --delete-key "USERNAME_HERE"
```
