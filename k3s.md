Install:
```sh
wget -O - https://get.k3s.io | INSTALL_K3S_EXEC="server --disable traefik" sh
```

Copy context:
```sh
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $USER:$USER ~/.kube/config
chmod 0600 ~/.kube/config
```

Uninstall:
```sh
# To uninstall K3s from a server node
/usr/local/bin/k3s-uninstall.sh

# To uninstall K3s from an agent node
/usr/local/bin/k3s-agent-uninstall.sh
```
