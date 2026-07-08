Add user to sudoers (/etc/sudoers):

    # Allow members of group sudo to execute any command
    %sudo   ALL=(ALL:ALL) ALL
    webmaster   ALL=NOPASSWD:ALL

Via command:
```shell
echo "myuser ALL=(ALL:ALL) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/myuser
```
