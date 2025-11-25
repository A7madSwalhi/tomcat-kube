# Project Summary & Architecture

Complete documentation of the Tomcat application Kubernetes deployment architecture.

---

## 📋 Project Overview

This project demonstrates a complete containerized Tomcat web application deployment using Kubernetes with Helm charts supporting multiple environments (Development, Production, and AUT).

### Technology Stack

```
Frontend/Application:
- Tomcat 9.x (Web Server)
- Java 11+ (Application Runtime)
- Jakarta Servlet API

Backend/Data:
- MySQL 8.0 (Database)
- Maven (Build Tool)

Orchestration:
- Kubernetes (Container Orchestration)
- Helm (Package Manager)
- Docker (Containerization)
```

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    Kubernetes Cluster                       │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           Namespace: tomcat-prod                     │   │
│  ├──────────────────────────────────────────────────────┤   │
│  │                                                       │   │
│  │  ┌─────────────────────┐  ┌──────────────────────┐  │   │
│  │  │  Tomcat Pod (×5)    │  │   MySQL Pod          │  │   │
│  │  │                     │  │                      │  │   │
│  │  │ - Replica 1         │  │ - Database Server    │  │   │
│  │  │ - Replica 2         │  │ - myapp_prod DB      │  │   │
│  │  │ - Replica 3         │  │ - 50Gi Storage       │  │   │
│  │  │ - Replica 4         │  │ - Init Script        │  │   │
│  │  │ - Replica 5         │  │                      │  │   │
│  │  │                     │  │                      │  │   │
│  │  │ Port: 9999          │  │ Port: 3306           │  │   │
│  │  │ Memory: 1-2GB       │  │ Memory: varies       │  │   │
│  │  └─────────────────────┘  └──────────────────────┘  │   │
│  │           │                       │                  │   │
│  │           └───────────┬───────────┘                  │   │
│  │                       │                              │   │
│  │           ┌───────────▼────────────┐                │   │
│  │           │  Service (ClusterIP)   │                │   │
│  │           │  tomcat-app:9999       │                │   │
│  │           └───────────┬────────────┘                │   │
│  │                       │                              │   │
│  │     ┌─────────────────┴──────────────────┐          │   │
│  │     │                                    │          │   │
│  │ ┌───▼──────────┐  ┌────────────────┐   │          │   │
│  │ │  ConfigMap   │  │    Secrets     │   │          │   │
│  │ │ - app-cm     │  │ - app-secret   │   │          │   │
│  │ │ - server-cm  │  │ - mysql-secret │   │          │   │
│  │ │ - init-cm    │  │                │   │          │   │
│  │ └──────────────┘  └────────────────┘   │          │   │
│  │                                         │          │   │
│  │  ┌──────────────────────────────────┐  │          │   │
│  │  │  PersistentVolumeClaim (50Gi)    │  │          │   │
│  │  │  mysql-pvc                       │  │          │   │
│  │  └──────────────────────────────────┘  │          │   │
│  │                                                    │   │
│  └────────────────────────────────────────────────────┘   │
│                                                            │
│  Similar namespaces for:                                  │
│  - tomcat (Development)                                   │
│  - tomcat-aut (Testing)                                   │
└────────────────────────────────────────────────────────────┘
```

---

## 📁 Directory Structure

```
tomcatapp/
├── README.md                          # Main documentation
├── HELM_GUIDE.md                      # Detailed Helm guide
├── QUICK_START.md                     # Quick installation
├── ARCHITECTURE.md                    # This file
│
├── mywebapp/                          # Application source code
│   ├── src/
│   │   ├── main/java/com/example/web/
│   │   │   ├── RegisterServlet.java  # User registration endpoint
│   │   │   └── DB.java               # Database connection
│   │   └── main/webapp/
│   │       ├── register.jsp          # Registration form
│   │       └── login.jsp             # Login page
│   ├── pom.xml                       # Maven dependencies
│   └── target/
│       └── mywebapp.war              # Compiled application
│
├── tomcat-helm/                       # Helm chart (RECOMMENDED)
│   ├── Chart.yaml                    # Chart metadata
│   ├── values.yaml                   # Development defaults
│   ├── README.md                      # Chart documentation
│   │
│   ├── templates/                    # Kubernetes manifests
│   │   ├── tomcat-deployment.yaml   # Tomcat with probes
│   │   ├── tomcat-service.yaml      # Tomcat service
│   │   ├── mysql-deployment.yaml    # MySQL server
│   │   ├── mysql-service.yaml       # MySQL service
│   │   ├── mysql-pvc.yaml           # MySQL storage
│   │   ├── mysql-secret.yaml        # MySQL credentials
│   │   ├── app-secret.yaml          # App secrets
│   │   ├── app-cm.yaml              # App configuration
│   │   ├── server-cm.yaml           # Tomcat config
│   │   └── mysql-init-script-cm.yaml # DB initialization
│   │
│   └── values/                       # Environment overrides
│       ├── values-prod.yaml          # Production values
│       └── values-aut.yaml           # AUT values
│
├── tomcat-static/                     # Static manifests (NOT RECOMMENDED)
│   ├── tomcat-deploy.yaml
│   ├── tomcat-svc.yaml
│   ├── mysql-deployment.yaml
│   ├── mysql-service.yaml
│   ├── mysql-pvc.yaml
│   ├── mysql-secret.yaml
│   ├── app-cm.yaml
│   ├── app-secret.yaml
│   └── server-cm.yaml
│
└── results-images/                    # Screenshots and docs
    ├── deployment-success.png
    ├── pods-running.png
    └── logs-verification.png
```

---

## 🔄 Deployment Workflow

### From Code to Production

```
1. Application Development
   ├─ Java source code (RegisterServlet.java, DB.java)
   ├─ Web pages (register.jsp, login.jsp)
   └─ MySQL database schema

2. Build Phase (Maven)
   ├─ Compile Java code
   ├─ Package as WAR file
   └─ Create Docker image
       └─ Dockerfile uses: tomcat:9 + mywebapp.war

3. Container Registry
   └─ Push to Docker Hub: ahmadalsawalhi/tomcat-app:v1

4. Kubernetes Manifests
   ├─ Static approach (not recommended)
   │   └─ Hardcoded YAML files in tomcat-static/
   │
   └─ Helm approach (recommended)
       ├─ Chart.yaml (metadata)
       ├─ values.yaml (development)
       ├─ templates/ (dynamic manifests)
       └─ values/ (environment overrides)

5. Installation
   ├─ Development: helm install . -n tomcat
   ├─ Production: helm install . -n tomcat-prod -f values-prod.yaml
   └─ AUT: helm install . -n tomcat-aut -f values-aut.yaml

6. Kubernetes Deployment
   ├─ Namespaces created
   ├─ Pods deployed (Tomcat + MySQL)
   ├─ Services created (internal networking)
   ├─ ConfigMaps and Secrets applied
   ├─ PersistentVolumes mounted
   └─ Init scripts execute (database setup)

7. Application Running
   ├─ Tomcat listens on configured port
   ├─ MySQL database initialized with users table
   ├─ Liveness probes monitor health
   ├─ Readiness probes handle traffic
   └─ Application ready for users
```

---

## 🎯 Key Design Decisions

### 1. Why Helm Instead of Static Manifests?

**Static Manifests (tomcat-static/):**
```yaml
replicas: 3
port: 8888
database: myapp
storage: 10Gi
```
❌ Same configuration everywhere
❌ Copy-paste for each environment
❌ Error-prone maintenance

**Helm (tomcat-helm/):**
```yaml
# values.yaml (dev)
tomcat.replicas: 3
tomcat.port: 8888

# values-prod.yaml (prod)
tomcat.replicas: 5
tomcat.port: 9999
```
✅ Single source of truth
✅ Environment-specific overrides
✅ Reusable templates

### 2. Separate Databases per Environment

- **myapp** (Development) - For testing
- **myapp_prod** (Production) - Real user data
- **myapp_aut** (AUT) - Automated testing

**Why?** Isolation prevents test data from affecting production.

### 3. Different Ports per Environment

- **8888** (Dev) - Developer access
- **9999** (Prod) - Production traffic
- **7777** (AUT) - Test runners

**Why?** Prevents accidental deployments and port conflicts.

### 4. Dynamic Initialization

```yaml
# Init script in ConfigMap
CREATE DATABASE IF NOT EXISTS {{ .Values.mysql.database }};
CREATE TABLE IF NOT EXISTS users ( ... );
```

**Why?** Automatic database setup, no manual SQL needed.

### 5. Resource Limits (Best Practice)

```yaml
resources:
  requests:
    memory: "256Mi"  # Minimum guaranteed
    cpu: "250m"      # Minimum guaranteed
  limits:
    memory: "512Mi"  # Maximum allowed
    cpu: "500m"      # Maximum allowed
```

**Why?** Prevents noisy neighbor problems and ensures fair resource allocation.

---

## 📊 Environment Comparison Matrix

| Aspect | Development | Production | AUT |
|--------|-------------|-----------|-----|
| **Namespace** | tomcat | tomcat-prod | tomcat-aut |
| **Replicas** | 3 | 5 | 2 |
| **Port** | 8888 | 9999 | 7777 |
| **Database** | myapp | myapp_prod | myapp_aut |
| **Storage** | 10Gi | 50Gi | 20Gi |
| **Java Memory** | 512m-1024m | 1024m-2048m | 256m-512m |
| **Probe Delays** | Short | Long | Medium |
| **Use Case** | Local testing | Live production | Automated tests |
| **Data** | Ephemeral | Persistent | Test data |
| **Cost** | Low | High | Low-Medium |

---

## 🔐 Security Considerations

### Current Implementation

✅ **Good Practices:**
- Separate namespaces per environment
- Kubernetes Secrets for sensitive data
- ConfigMaps for non-sensitive config
- Service isolation within cluster

⚠️ **Improvements Needed:**
- Use Sealed Secrets for production
- External secret management (Vault)
- Network policies for pod communication
- RBAC (Role-Based Access Control)
- Image signing and verification

### Production Security Checklist

```
[ ] Use Sealed Secrets or Vault for passwords
[ ] Enable RBAC on cluster
[ ] Implement NetworkPolicies
[ ] Use private container registry
[ ] Enable pod security policies
[ ] Regular security updates
[ ] Monitor and log all access
[ ] Use TLS/SSL certificates
[ ] Implement resource quotas
[ ] Set up security scanning
```

---

## 📈 Scaling Strategy

### Horizontal Scaling

```yaml
# values-prod.yaml
tomcat:
  replicas: 5  # Already configured

# To scale more:
helm upgrade tomcat-prod . \
  --set tomcat.replicas=10 \
  -n tomcat-prod
```

### Vertical Scaling

```yaml
# values-prod.yaml
configMaps:
  javaInitialMemory: "1024m"  # More memory
  javaMaxMemory: "2048m"

# Or Kubernetes limits:
resources:
  limits:
    memory: "2Gi"   # Increase from 512Mi
    cpu: "1000m"    # Increase from 500m
```

### Database Scaling

```yaml
# Current: Single MySQL pod
mysql:
  replicas: 1

# Production recommendation:
# - MySQL Replication (master-slave)
# - Or managed database service (AWS RDS, Cloud SQL)
```

---

## 🚨 Troubleshooting Guide

### Common Issues and Solutions

#### 1. Database Connection Error
```
Error: UnknownHostException: mysql: Name or service not known
```
**Cause:** Wrong database host in environment values
**Solution:** Verify `database.host` matches service name

#### 2. Pods Not Starting
```
Status: CrashLoopBackOff
```
**Cause:** Missing ConfigMaps, Secrets, or bad image
**Solution:** `kubectl describe pod <name>` and check logs

#### 3. Port Already in Use
```
Error: bind: permission denied
```
**Cause:** Port conflict or insufficient privileges
**Solution:** Use different port or change port in values

#### 4. Storage Issues
```
Error: PersistentVolumeClaim not bound
```
**Cause:** No storage class available
**Solution:** Check `kubectl get storageclass` or provide storage

---

## 🔄 Continuous Integration/Deployment

### Suggested CI/CD Pipeline

```yaml
name: Deploy Tomcat

on:
  push:
    branches: [main, develop]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Build with Maven
        run: mvn clean package
      
      - name: Build Docker Image
        run: docker build -t ahmadalsawalhi/tomcat-app:${{ github.sha }} .
      
      - name: Push to Registry
        run: docker push ahmadalsawalhi/tomcat-app:${{ github.sha }}
  
  deploy-dev:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Dev
        run: |
          helm upgrade --install tomcat-app ./tomcat-helm \
            -n tomcat \
            --set tomcat.image.tag=${{ github.sha }}
  
  deploy-prod:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Deploy to Production
        run: |
          helm upgrade --install tomcat-prod ./tomcat-helm \
            -n tomcat-prod \
            -f values.yaml \
            -f values/values-prod.yaml \
            --set tomcat.image.tag=${{ github.sha }}
```

---

## 📚 Learning Outcomes

By following this project, you'll learn:

✅ Containerization with Docker
✅ Kubernetes deployments and services
✅ Helm charts and templating
✅ ConfigMaps and Secrets management
✅ Persistent storage in Kubernetes
✅ Application health probes
✅ Multi-environment deployments
✅ Database initialization in containers
✅ Service discovery and networking
✅ Production best practices

---

## 🔗 Related Files

- **README.md** - Complete documentation
- **HELM_GUIDE.md** - Detailed Helm guide
- **QUICK_START.md** - Quick installation
- **mywebapp/pom.xml** - Application dependencies
- **tomcat-helm/Chart.yaml** - Helm metadata
- **tomcat-helm/values.yaml** - Default configuration

---

## 📞 Support Resources

1. **Kubernetes Documentation:** https://kubernetes.io/docs/
2. **Helm Documentation:** https://helm.sh/docs/
3. **Tomcat Documentation:** https://tomcat.apache.org/
4. **Docker Documentation:** https://docs.docker.com/

---

**Last Updated:** November 25, 2025
**Author:** Ahmad Alsawalhi
**Status:** Production Ready
