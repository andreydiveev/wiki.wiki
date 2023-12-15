Install helm:
```sh
wget -O - https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

---

Install Ingress Nginx:
```sh
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm install ingress-nginx ingress-nginx/ingress-nginx -n ingress-nginx --create-namespace
```

Uninstall Ingress Nginx:
```sh
helm uninstall ingress-nginx -n ingress-nginx
```

---