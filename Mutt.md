Receiving via IMAP:
```
# .muttrc

set imap_user = myusername@yandex.ru
set imap_pass = mypassword

set sort_aux = reverse-date-received
set sort = threads
set sort_re

set folder = imaps://imap.yandex.ru:993
unset record  # Gmail does this automatically

set spoolfile = +INBOX
mailboxes +INBOX

set from = $my_address
alternates $my_address

set message_cachedir = ~/.cache/mutt
set header_cache = $message_cachedir
```