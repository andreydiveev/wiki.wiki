Test mail from curl:
```sh
curl --url 'smtp://mailhog:1025' \
  --mail-from 'sender@example.com' \
  --mail-rcpt 'recipient@example.com' \
  -T <(echo -e "Subject: Test")
```