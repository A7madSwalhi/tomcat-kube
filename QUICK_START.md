# Quick Installation Guide

Fast reference for deploying the Tomcat application using Helm.

---

## 📋 Prerequisites

```bash
# Check kubectl is installed
kubectl version --client

# Check Helm is installed
helm version

# Ensure cluster is accessible
kubectl cluster-info
```

---

## 🚀 Three-Command Installation

### Development (Default)

```bash
cd tomcat-helm
helm install tomcat-app . -n tomcat --create-namespace
```

**Result:**
- Namespace: `tomcat`
- Replicas: 3
- Port: 8888
- Database: `myapp`

---

### Production

```bash
cd tomcat-helm
helm install tomcat-prod . -n tomcat-prod --create-namespace \
  -f values.yaml -f values/values-prod.yaml
```

**Result:**
- Namespace: `tomcat-prod`
- Replicas: 5
- Port: 9999
- Database: `myapp_prod`

---

### AUT (Testing)

```bash
cd tomcat-helm
helm install tomcat-aut . -n tomcat-aut --create-namespace \
  -f values.yaml -f values/values-aut.yaml
```

**Result:**
- Namespace: `tomcat-aut`
- Replicas: 2
- Port: 7777
- Database: `myapp_aut`

---

## ✅ Verify Installation

```bash
# Check pods
kubectl get pods -n tomcat-prod

# Check services
kubectl get svc -n tomcat-prod

# Check deployment
kubectl get deployment -n tomcat-prod

# View logs
kubectl logs deployment/tomcat-app -n tomcat-prod

# Port forward to access app
kubectl port-forward svc/tomcat-app 9999:9999 -n tomcat-prod
# Access at: http://localhost:9999
```

---

## 🔄 Common Operations

### Update Configuration

```bash
helm upgrade tomcat-prod ./tomcat-helm \
  -n tomcat-prod \
  -f values.yaml \
  -f values/values-prod.yaml
```

### Rollback to Previous Version

```bash
helm rollback tomcat-prod -n tomcat-prod
```

### Delete Release

```bash
helm uninstall tomcat-prod -n tomcat-prod
```

### View Current Configuration

```bash
helm get values tomcat-prod -n tomcat-prod
```

---

## 📊 Multi-Environment Comparison

| Command | Dev | Prod | AUT |
|---------|-----|------|-----|
| Install | `helm install tomcat-app . -n tomcat --create-namespace` | `helm install tomcat-prod . -n tomcat-prod --create-namespace -f values.yaml -f values/values-prod.yaml` | `helm install tomcat-aut . -n tomcat-aut --create-namespace -f values.yaml -f values/values-aut.yaml` |
| Namespace | tomcat | tomcat-prod | tomcat-aut |
| Port | 8888 | 9999 | 7777 |
| Replicas | 3 | 5 | 2 |
| Database | myapp | myapp_prod | myapp_aut |

---

## 🆘 Troubleshooting

### Pods Not Starting

```bash
# Check pod status
kubectl describe pod <pod-name> -n tomcat-prod

# View logs
kubectl logs <pod-name> -n tomcat-prod
```

### Database Connection Error

```bash
# Verify MySQL is running
kubectl get pods -n tomcat-prod | grep mysql

# Check database exists
kubectl exec -it <mysql-pod> -n tomcat-prod -- \
  mysql -u root -p<password> -e "SHOW DATABASES;"
```

### Port Conflict

```bash
# Use different port with override
helm install tomcat-custom . \
  -n tomcat-custom \
  --create-namespace \
  --set tomcat.port=8889
```

---

## 📚 Full Documentation

See `README.md` for comprehensive documentation and `HELM_GUIDE.md` for Helm details.

---

**Last Updated:** November 25, 2025
