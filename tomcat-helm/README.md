# Tomcat App Helm Chart

A complete Helm chart for deploying a Tomcat application with MySQL database.

## Chart Structure

```
tomcat-helm/
├── Chart.yaml              # Chart metadata
├── values.yaml             # Default values
├── values/
│   ├── values-prod.yaml    # Production environment values
│   └── values-aut.yaml     # AUT environment values
└── templates/              # Kubernetes manifests
    ├── tomcat-deployment.yaml
    ├── tomcat-service.yaml
    ├── app-cm.yaml
    ├── app-secret.yaml
    ├── server-cm.yaml
    ├── mysql-deployment.yaml
    ├── mysql-service.yaml
    ├── mysql-pvc.yaml
    ├── mysql-secret.yaml
    └── mysql-init-script-cm.yaml
```

## Installation

### Default (Development)
```bash
helm install tomcat-app ./tomcat-helm -n tomcat --create-namespace
```

### Production Environment
```bash
helm install tomcat-app ./tomcat-helm \
  -n tomcat-prod \
  --create-namespace \
  -f tomcat-helm/values.yaml \
  -f tomcat-helm/values/values-prod.yaml
```

### AUT (Automated User Testing) Environment
```bash
helm install tomcat-app ./tomcat-helm \
  -n tomcat-aut \
  --create-namespace \
  -f tomcat-helm/values.yaml \
  -f tomcat-helm/values/values-aut.yaml
```

## Configuration

### Key Values

| Parameter | Default | Description |
|-----------|---------|-------------|
| `namespace` | `tomcat` | Kubernetes namespace |
| `tomcat.replicas` | `3` | Number of Tomcat pods |
| `tomcat.image.tag` | `v1` | Tomcat image tag |
| `tomcat.port` | `8888` | Tomcat port |
| `mysql.enabled` | `true` | Enable MySQL deployment |
| `mysql.storage` | `10Gi` | MySQL persistent volume size |
| `mysql.rootPassword` | `rootpass` | MySQL root password |

## Environment-Specific Overrides

### Production
- **Replicas**: 5 (High availability)
- **Storage**: 50Gi (Large storage)
- **Namespace**: `tomcat-prod`
- **Secure passwords** for production

### AUT
- **Replicas**: 2 (Test environment)
- **Storage**: 20Gi (Medium storage)
- **Namespace**: `tomcat-aut`
- **Test passwords** for testing

## Upgrading

To update an existing release with new values:

```bash
# Production
helm upgrade tomcat-app ./tomcat-helm \
  -n tomcat-prod \
  -f tomcat-helm/values.yaml \
  -f tomcat-helm/values/values-prod.yaml

# AUT
helm upgrade tomcat-app ./tomcat-helm \
  -n tomcat-aut \
  -f tomcat-helm/values.yaml \
  -f tomcat-helm/values/values-aut.yaml
```

## Uninstalling

```bash
helm uninstall tomcat-app -n tomcat-prod
helm uninstall tomcat-app -n tomcat-aut
```
