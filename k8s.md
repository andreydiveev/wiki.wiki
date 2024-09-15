Install kubectl:
```
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```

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

Kubernetes Dashboard:
```sh
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml
```