# Tomcat Application with Kubernetes Deployment

This repository contains a complete Tomcat web application with Kubernetes deployment using both static manifests and Helm charts for different environments (Development, Production, and AUT - Automated User Testing).

## 📁 Repository Structure

```
.
├── mywebapp/                    # Tomcat web application source code
│   ├── src/                     # Java source files
│   ├── pom.xml                  # Maven configuration
│   └── target/                  # Compiled WAR file
├── tomcat-helm/                 # Helm chart for Kubernetes deployment
│   ├── Chart.yaml               # Helm chart metadata
│   ├── values.yaml              # Default values (Development)
│   ├── templates/               # Kubernetes manifest templates
│   │   ├── tomcat-deployment.yaml
│   │   ├── tomcat-service.yaml
│   │   ├── mysql-deployment.yaml
│   │   ├── mysql-service.yaml
│   │   ├── mysql-pvc.yaml
│   │   ├── mysql-secret.yaml
│   │   ├── app-secret.yaml
│   │   ├── app-cm.yaml
│   │   ├── server-cm.yaml
│   │   └── mysql-init-script-cm.yaml
│   └── values/                  # Environment-specific values
│       ├── values-prod.yaml     # Production environment
│       └── values-aut.yaml      # AUT environment
├── tomcat-static/               # Static Kubernetes manifests (hardcoded)
│   ├── tomcat-deploy.yaml
│   ├── tomcat-svc.yaml
│   ├── mysql-deployment.yaml
│   ├── mysql-service.yaml
│   ├── mysql-pvc.yaml
│   ├── mysql-secret.yaml
│   ├── app-cm.yaml
│   ├── app-secret.yaml
│   └── server-cm.yaml
└── results-images/              # Screenshots and documentation images
```

---

## 🚀 Quick Start

### Prerequisites

- Kubernetes cluster (v1.20+)
- Helm 3.x
- kubectl configured with cluster access

### Deploy with Default Values (Development)

```bash
# Navigate to the Helm chart directory
cd tomcat-helm

# Install the Helm chart
helm install tomcat-app . -n tomcat --create-namespace
```

---

## 🐳 Application Overview

### MyWebApp
A Java-based Tomcat web application with MySQL database backend.

**Features:**
- User registration and login system
- MySQL database integration
- RESTful endpoints
- Configuration via environment variables

**Technology Stack:**
- Java 11+
- Tomcat 9.x
- Maven
- MySQL 8.0
- Jakarta Servlet API

---

## 📊 Deployment Approaches

### 1. Static Kubernetes Manifests (tomcat-static/)

Hardcoded manifest files for simple deployments. **Not recommended for production** as values are hardcoded.

**Deployment:**
```bash
cd tomcat-static/
kubectl apply -f .
```

**Pros:**
- Simple and straightforward
- No tool dependencies (just kubectl)

**Cons:**
- Hardcoded values for each environment
- Difficult to maintain multiple environments
- No reusability

---

### 2. Helm Chart (tomcat-helm/) - **Recommended**

Dynamic deployment using Helm with environment-specific value overrides.

---

## 🎯 Helm Chart Architecture

### Chart Structure

```yaml
Chart.yaml                          # Chart metadata
├── Metadata
│   ├── name: tomcat-app
│   ├── version: 0.1.0
│   └── appVersion: 1.0

values.yaml                         # Base/Default values
├── tomcat configuration
├── mysql configuration
├── database settings
└── secrets

templates/                          # Kubernetes manifests
├── Deployment templates (dynamic)
├── Service templates
├── ConfigMap templates
├── Secret templates
└── PVC templates

values/                             # Environment overrides
├── values-prod.yaml
└── values-aut.yaml
```

### How Helm Values Work

Helm merges values in this order (later ones override earlier):
1. **Base values.yaml** (Development defaults)
2. **Environment values files** (values-prod.yaml or values-aut.yaml)
3. **Command-line overrides** (--set or -f flags)

**Example:**
```yaml
# values.yaml (Base)
tomcat:
  replicas: 3
  port: 8888

# values-prod.yaml (Production override)
tomcat:
  replicas: 5
  port: 9999

# Result after merge: replicas=5, port=9999
```

---

## 📦 Templates Explanation

### 1. **tomcat-deployment.yaml**
Deploys Tomcat application with:
- Configurable replicas
- Port from values (8888 for dev, 9999 for prod, 7777 for aut)
- Liveness and readiness probes
- Environment variables from ConfigMaps and Secrets
- Volume mounts for server.xml configuration

```yaml
# Using values:
replicas: {{ .Values.tomcat.replicas }}
port: {{ .Values.tomcat.port }}
image: {{ .Values.tomcat.image.repository }}:{{ .Values.tomcat.image.tag }}
```

### 2. **mysql-deployment.yaml**
Deploys MySQL database with:
- Configurable storage size
- Automatic database and table initialization
- Init script from ConfigMap
- Persistent storage

### 3. **mysql-init-script-cm.yaml**
Creates database and users table automatically:
```sql
CREATE DATABASE IF NOT EXISTS {{ .Values.mysql.database }};
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) UNIQUE,
    password VARCHAR(100),
    fullname VARCHAR(100),
    email VARCHAR(100)
);
```

### 4. **server-cm.yaml**
Tomcat server.xml configuration with dynamic port:
```xml
<Connector port="{{ .Values.tomcat.port }}" ... />
```

### 5. **app-cm.yaml**
Application environment variables:
```yaml
DB_HOST: {{ .Values.database.host }}
DB_NAME: {{ .Values.mysql.database }}
JAVA_INITIAL_MEMORY: {{ .Values.configMaps.javaInitialMemory }}
JAVA_MAX_MEMORY: {{ .Values.configMaps.javaMaxMemory }}
```

### 6. **app-secret.yaml** & **mysql-secret.yaml**
Kubernetes Secrets for sensitive data:
- Database passwords
- Root credentials

---

## 🔧 Environment Configuration

### Development (Default)
**File:** `values.yaml`

```yaml
tomcat:
  replicas: 3
  port: 8888
  image:
    tag: v1

mysql:
  storage: 10Gi
  database: myapp

configMaps:
  javaInitialMemory: "512m"
  javaMaxMemory: "1024m"
```

**Deployment:**
```bash
helm install tomcat-app ./tomcat-helm -n tomcat --create-namespace
```

---

### Production
**File:** `values/values-prod.yaml`

```yaml
tomcat:
  replicas: 5           # High availability
  port: 9999            # Different port
  livenessProbe:
    initialDelaySeconds: 45
    periodSeconds: 15

mysql:
  storage: 50Gi         # Larger storage
  rootPassword: prod-secure-root-password-123
  database: myapp_prod  # Separate database

configMaps:
  javaInitialMemory: "1024m"   # More memory
  javaMaxMemory: "2048m"
```

**Deployment:**
```bash
helm install tomcat-prod ./tomcat-helm \
  -n tomcat-prod \
  --create-namespace \
  -f tomcat-helm/values.yaml \
  -f tomcat-helm/values/values-prod.yaml
```

**Key Differences:**
- 5 replicas instead of 3 (high availability)
- Port 9999 instead of 8888
- Database: `myapp_prod` instead of `myapp`
- 50Gi storage instead of 10Gi
- Larger Java memory allocation
- Production-grade passwords
- Longer probe timeouts

---

### AUT (Automated User Testing)
**File:** `values/values-aut.yaml`

```yaml
tomcat:
  replicas: 2           # Test environment
  port: 7777            # Different port
  livenessProbe:
    initialDelaySeconds: 20

mysql:
  storage: 20Gi
  database: myapp_aut   # Separate database

configMaps:
  javaInitialMemory: "256m"    # Less memory
  javaMaxMemory: "512m"
```

**Deployment:**
```bash
helm install tomcat-aut ./tomcat-helm \
  -n tomcat-aut \
  --create-namespace \
  -f tomcat-helm/values.yaml \
  -f tomcat-helm/values/values-aut.yaml
```

**Key Differences:**
- 2 replicas (testing environment)
- Port 7777 (different from prod and dev)
- Database: `myapp_aut` for isolated testing
- Smaller storage (20Gi)
- Lower Java memory

---

## 📋 Step-by-Step Helm Installation

### Step 1: Navigate to Helm Chart
```bash
cd tomcat-helm
```

### Step 2: Validate Chart
```bash
helm lint .
```

### Step 3: Template Rendering (Preview)
```bash
# View rendered manifests without installing
helm template tomcat-app . > manifests.yaml

# Or for specific environment
helm template tomcat-prod . \
  -f values.yaml \
  -f values/values-prod.yaml
```

### Step 4: Install Release

**Development:**
```bash
helm install tomcat-app . \
  -n tomcat \
  --create-namespace
```

**Production:**
```bash
helm install tomcat-prod . \
  -n tomcat-prod \
  --create-namespace \
  -f values.yaml \
  -f values/values-prod.yaml
```

**AUT:**
```bash
helm install tomcat-aut . \
  -n tomcat-aut \
  --create-namespace \
  -f values.yaml \
  -f values/values-aut.yaml
```

### Step 5: Verify Installation
```bash
# Check pods
kubectl get pods -n tomcat-prod

# Check services
kubectl get svc -n tomcat-prod

# Check ConfigMaps and Secrets
kubectl get cm,secret -n tomcat-prod

# View logs
kubectl logs -f deployment/tomcat-app -n tomcat-prod
```

---

## 🔄 Updating Deployments

### Update with New Values
```bash
# Production update
helm upgrade tomcat-prod ./tomcat-helm \
  -n tomcat-prod \
  -f tomcat-helm/values.yaml \
  -f tomcat-helm/values/values-prod.yaml
```

### Rollback to Previous Release
```bash
helm rollback tomcat-prod -n tomcat-prod
```

### View Release History
```bash
helm history tomcat-prod -n tomcat-prod
```

---

## 🗑️ Uninstall Releases

```bash
# Uninstall development
helm uninstall tomcat-app -n tomcat

# Uninstall production
helm uninstall tomcat-prod -n tomcat-prod

# Uninstall AUT
helm uninstall tomcat-aut -n tomcat-aut

# Delete namespace (optional)
kubectl delete namespace tomcat-prod
```

---

## 🔐 Secrets Management

### Current Approach (Development)
Values are stored in YAML files. **NOT SECURE for production**.

**Production Recommendation:**
Use external secret management:
- **Sealed Secrets**
- **HashiCorp Vault**
- **AWS Secrets Manager**
- **Azure Key Vault**

**Example with Sealed Secrets:**
```bash
# Install Sealed Secrets controller
kubectl apply -f https://github.com/bitnami-labs/sealed-secrets/releases/download/v0.18.0/controller.yaml

# Create sealed secret
echo -n 'mypassword' | kubectl create secret generic mysecret --dry-run=client --from-file=password=/dev/stdin -o yaml | kubeseal -f -
```

---

## 📊 Comparison Table

| Feature | Development | Production | AUT |
|---------|-------------|-----------|-----|
| **Replicas** | 3 | 5 | 2 |
| **Port** | 8888 | 9999 | 7777 |
| **Database** | myapp | myapp_prod | myapp_aut |
| **Storage** | 10Gi | 50Gi | 20Gi |
| **Java Memory** | 512m-1024m | 1024m-2048m | 256m-512m |
| **Namespace** | tomcat | tomcat-prod | tomcat-aut |

---

## 🐛 Troubleshooting

### Issue: Database Connection Error
**Error:** `UnknownHostException: mysql: Name or service not known`

**Solution:** Ensure MySQL service is running in correct namespace
```bash
kubectl get svc -n tomcat-prod | grep mysql
```

### Issue: Pod CrashLoopBackOff
**Causes:**
- Image pull errors
- Missing secrets/configmaps
- Database not initialized

**Debug:**
```bash
kubectl describe pod <pod-name> -n tomcat-prod
kubectl logs <pod-name> -n tomcat-prod
```

### Issue: Database Password Not Matching
**Solution:** Ensure secrets are correctly created
```bash
kubectl get secret app-secret -n tomcat-prod -o yaml
```

---

## 📖 Helm Commands Reference

```bash
# Create new release
helm install <release-name> <chart-path> -n <namespace> --create-namespace

# Update existing release
helm upgrade <release-name> <chart-path> -n <namespace>

# Rollback to previous version
helm rollback <release-name> <revision> -n <namespace>

# List releases
helm list -n <namespace>

# Show release values
helm get values <release-name> -n <namespace>

# Show release manifests
helm get manifest <release-name> -n <namespace>

# Validate chart
helm lint <chart-path>

# Template rendering
helm template <release-name> <chart-path> -f values.yaml
```

---

## 🔗 Directory Reference

| Directory | Purpose |
|-----------|---------|
| `mywebapp/` | Application source code and build |
| `tomcat-helm/` | Helm chart with templates and values |
| `tomcat-helm/templates/` | Kubernetes manifest templates |
| `tomcat-helm/values/` | Environment-specific value files |
| `tomcat-static/` | Static manifests (not recommended) |
| `results-images/` | Screenshots and documentation |

---

## 📝 Key Learnings

### Value Merging
```bash
# Base values (development)
helm install app . -n dev

# Base + environment override
helm install app . -n prod -f values/values-prod.yaml

# Base + environment + CLI override
helm install app . -n prod \
  -f values/values-prod.yaml \
  --set tomcat.replicas=10
```

### Template Conditionals
```yaml
{{- if .Values.mysql.enabled }}
# This section only renders if mysql.enabled is true
{{- end }}
```

### Dynamic Configuration
```yaml
# In templates, reference values dynamically
port: {{ .Values.tomcat.port }}
database: {{ .Values.mysql.database }}
replicas: {{ .Values.tomcat.replicas }}
```

---

## 🎯 Final Results & Screenshots

### Production Environment - Deployed Successfully

![Tomcat Production Deployment](results-images/Tomcat-prod.png)

**Production Configuration:**
- ✅ Helm chart deployed with `values-prod.yaml`
- ✅ 5 Tomcat replicas running
- ✅ Port: 9999
- ✅ MySQL database: `myapp_prod`
- ✅ Storage: 50Gi
- ✅ Application fully functional with database integration

---

### AUT (Automated User Testing) Environment - Deployed Successfully

![Tomcat AUT Deployment](results-images/tomcat-aut.png)

**AUT Configuration:**
- ✅ Helm chart deployed with `values-aut.yaml`
- ✅ 2 Tomcat replicas running
- ✅ Port: 7777
- ✅ MySQL database: `myapp_aut`
- ✅ Storage: 20Gi
- ✅ Application ready for automated testing

---

### Comparison: Production vs AUT Environments

![Prod and AUT Comparison](results-images/prod\ and\ aut\ .png)

**Key Differences:**
| Aspect | Production | AUT |
|--------|-----------|-----|
| Replicas | 5 | 2 |
| Port | 9999 | 7777 |
| Database | myapp_prod | myapp_aut |
| Storage | 50Gi | 20Gi |
| Java Heap | 1024m-2048m | 256m-512m |
| Namespace | tomcat-prod | tomcat-aut |

---

## 📊 Deployment Summary

✅ **What Was Accomplished:**

1. **Application Development**
   - Built Tomcat web application with MySQL integration
   - User registration and authentication system
   - JDBC connection pooling
   - RESTful APIs

2. **Static Kubernetes Deployment**
   - Created hardcoded YAML manifests in `tomcat-static/`
   - Configured MySQL with persistent storage
   - Set up environment variables and secrets
   - Implemented health checks

3. **Helm Chart Creation**
   - Built complete Helm chart in `tomcat-helm/`
   - Created reusable templates for all components
   - Implemented environment-specific value files
   - Configured for dynamic deployments

4. **Multi-Environment Support**
   - **Development**: Default configuration (port 8888)
   - **Production**: High-availability setup (port 9999, 5 replicas)
   - **AUT**: Testing environment (port 7777, 2 replicas)

5. **Database Initialization**
   - Automated table creation on deployment
   - Environment-specific database names
   - Secure credentials management

---

## 🎓 Learning Outcomes

Through this project, you learned:

✓ Containerized Tomcat applications with Docker  
✓ Static Kubernetes manifest creation  
✓ Helm chart development and templating  
✓ Multi-environment configuration management  
✓ MySQL integration in Kubernetes  
✓ Persistent storage with PersistentVolumeClaims  
✓ Secret and ConfigMap management  
✓ Health probes (liveness and readiness)  
✓ Kubernetes best practices  

---

## 🎓 Best Practices

✅ **Do:**
- Use separate namespaces for each environment
- Store sensitive data in Secrets
- Use environment-specific value files
- Implement resource limits
- Monitor and log deployments
- Version your Helm charts

❌ **Don't:**
- Hardcode values in templates
- Mix environments in one namespace
- Store passwords in ConfigMaps
- Use latest image tags
- Deploy without probes
- Skip resource limits

---

## 📞 Support

For issues or questions:
1. Check Kubernetes pod logs
2. Verify Helm value files
3. Validate manifests with `helm template`
4. Review troubleshooting section above

---

## 📄 License

This project is open source. See LICENSE file for details.

---

**Last Updated:** November 25, 2025
