# Helm Chart Development Guide

A detailed guide on how the Tomcat Helm chart was created and how to use it effectively.

---

## 📚 Table of Contents

1. [Chart Creation Process](#chart-creation-process)
2. [Template Design](#template-design)
3. [Values Structure](#values-structure)
4. [Installation Methods](#installation-methods)
5. [Advanced Usage](#advanced-usage)

---

## 🛠️ Chart Creation Process

### Step 1: Chart Initialization

**What We Did:**
```bash
mkdir -p tomcat-helm/templates
mkdir -p tomcat-helm/values
```

**Result:**
- `Chart.yaml` - Chart metadata
- `values.yaml` - Default configuration
- `templates/` - Kubernetes manifest templates
- `values/` - Environment-specific overrides

### Step 2: Create Chart Metadata

**File:** `Chart.yaml`
```yaml
apiVersion: v2
name: tomcat-app
description: A Helm chart for Tomcat application with MySQL
type: application
version: 0.1.0
appVersion: "1.0"
```

**Purpose:**
- `apiVersion: v2` - Latest Helm 3 API
- `name` - Chart identifier
- `version` - Chart version (semantic versioning)
- `appVersion` - Application version

### Step 3: Define Base Values

**File:** `values.yaml`

This is the foundation for all environments. Default values are for development.

```yaml
tomcat:
  replicas: 3                           # Default: 3 replicas
  image:
    repository: ahmadalsawalhi/tomcat-app
    tag: v1
  port: 8888                            # Default: port 8888

mysql:
  enabled: true
  image: mysql:8.0
  port: 3306
  storage: 10Gi                         # Default: 10Gi
  database: myapp                       # Default database

database:
  host: mysql                           # Kubernetes service name
  port: 3306
  name: myapp
  user: appuser
```

### Step 4: Create Templates

**Templates convert static YAML to dynamic manifests.**

#### Example: Tomcat Deployment Template

**File:** `templates/tomcat-deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Values.configMaps.appName }}
spec:
  replicas: {{ .Values.tomcat.replicas }}  # Dynamic replicas
  template:
    spec:
      containers:
      - name: tomcat
        image: {{ .Values.tomcat.image.repository }}:{{ .Values.tomcat.image.tag }}
        ports:
        - containerPort: {{ .Values.tomcat.port }}  # Dynamic port
```

**How It Works:**
- `{{ .Values.tomcat.replicas }}` → Gets value from values.yaml
- When installed with prod values → replicas=5
- When installed with aut values → replicas=2
- When installed with default → replicas=3

#### Example: MySQL Init Script Template

**File:** `templates/mysql-init-script-cm.yaml`

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: mysql-init-script
data:
  init.sql: |
    CREATE DATABASE IF NOT EXISTS {{ .Values.mysql.database }};
    USE {{ .Values.mysql.database }};
    CREATE TABLE IF NOT EXISTS users ( ... );
```

**Why Dynamic Database Names?**
- Development: `myapp`
- Production: `myapp_prod`
- AUT: `myapp_aut`

Each environment has isolated data!

### Step 5: Create Environment-Specific Values

#### Production Values

**File:** `values/values-prod.yaml`

```yaml
tomcat:
  replicas: 5              # Override: more replicas
  port: 9999               # Override: different port

mysql:
  storage: 50Gi            # Override: larger storage
  database: myapp_prod     # Override: production database

configMaps:
  javaInitialMemory: "1024m"   # Override: more memory
  javaMaxMemory: "2048m"
```

**What Gets Merged:**
- Base values.yaml: `replicas=3, port=8888, storage=10Gi`
- values-prod.yaml: `replicas=5, port=9999, storage=50Gi`
- **Result:** `replicas=5, port=9999, storage=50Gi` (prod values override base)

#### AUT Values

**File:** `values/values-aut.yaml`

Similar structure but for testing environment:
```yaml
tomcat:
  replicas: 2
  port: 7777

mysql:
  storage: 20Gi
  database: myapp_aut
```

---

## 📋 Template Design Patterns

### 1. Conditional Rendering

**Use Case:** Only deploy MySQL if enabled

```yaml
{{- if .Values.mysql.enabled }}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql
spec:
  ...
{{- end }}
```

**When Mysql.enabled = true:** Template renders (deploys MySQL)
**When Mysql.enabled = false:** Template skipped (no MySQL)

### 2. Dynamic ConfigMaps

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-cm
data:
  DB_HOST: {{ .Values.database.host }}
  DB_PORT: "{{ .Values.mysql.port }}"
  DB_NAME: {{ .Values.mysql.database }}
  JAVA_MEMORY: "{{ .Values.configMaps.javaInitialMemory }}"
```

**Result (Dev):**
```yaml
DB_HOST: mysql
DB_NAME: myapp
JAVA_MEMORY: "512m"
```

**Result (Prod):**
```yaml
DB_HOST: mysql
DB_NAME: myapp_prod
JAVA_MEMORY: "1024m"
```

### 3. Resource Limits (Best Practice)

```yaml
containers:
- name: tomcat
  resources:
    requests:
      memory: "{{ .Values.resources.requests.memory }}"
      cpu: "{{ .Values.resources.requests.cpu }}"
    limits:
      memory: "{{ .Values.resources.limits.memory }}"
      cpu: "{{ .Values.resources.limits.cpu }}"
```

---

## 🎯 Values Structure Hierarchy

```
values.yaml (Base/Default)
    ↓
values/values-prod.yaml (Production Override)
    ↓
values/values-aut.yaml (AUT Override)
    ↓
--set flags (Command-line Override)
```

### Override Examples

**1. Complete Override**
```bash
helm install app . -f values/values-prod.yaml
# Uses ONLY prod values, ignores base
```

**2. Merge Override (Recommended)**
```bash
helm install app . \
  -f values.yaml \
  -f values/values-prod.yaml
# Base values + production overrides
```

**3. Partial CLI Override**
```bash
helm install app . \
  -f values.yaml \
  -f values/values-prod.yaml \
  --set tomcat.replicas=10
# Base + prod + CLI (highest priority)
```

---

## 📦 Installation Methods

### Method 1: Default (Development)

```bash
cd tomcat-helm
helm install tomcat-app . -n tomcat --create-namespace
```

**What Happens:**
1. Reads `Chart.yaml`
2. Loads `values.yaml` (defaults)
3. Renders all templates with default values
4. Creates resources in `tomcat` namespace

**Kubernetes Resources Created:**
- 3 Tomcat replicas (port 8888)
- 1 MySQL pod (database: myapp)
- ConfigMaps, Secrets, Services, PVC

### Method 2: Production (With Environment Overrides)

```bash
helm install tomcat-prod . \
  -n tomcat-prod \
  --create-namespace \
  -f values.yaml \
  -f values/values-prod.yaml
```

**What Happens:**
1. Reads `Chart.yaml`
2. Loads `values.yaml`
3. Merges `values/values-prod.yaml` (overrides)
4. Renders templates with merged values
5. Creates resources in `tomcat-prod` namespace

**Kubernetes Resources Created:**
- 5 Tomcat replicas (port 9999)
- 1 MySQL pod (database: myapp_prod)
- 50Gi storage (vs 10Gi default)

### Method 3: AUT (Testing Environment)

```bash
helm install tomcat-aut . \
  -n tomcat-aut \
  --create-namespace \
  -f values.yaml \
  -f values/values-aut.yaml
```

**Resources:**
- 2 Tomcat replicas (port 7777)
- 1 MySQL pod (database: myapp_aut)
- 20Gi storage

---

## 🔍 Template Rendering Process

### Example: What Happens During Installation

**Input Files:**
- `values.yaml`
- `values/values-prod.yaml`
- `templates/tomcat-deployment.yaml`

**Step 1: Merge Values**
```yaml
# values.yaml
tomcat.replicas: 3
tomcat.port: 8888

# values/values-prod.yaml
tomcat.replicas: 5
tomcat.port: 9999

# Merged result
tomcat.replicas: 5
tomcat.port: 9999
```

**Step 2: Render Template**
```yaml
# Template (before)
replicas: {{ .Values.tomcat.replicas }}
port: {{ .Values.tomcat.port }}

# Template (after rendering)
replicas: 5
port: 9999
```

**Step 3: Apply to Cluster**
```bash
kubectl apply -f rendered-manifests.yaml
```

### Verify Rendering Without Installing

```bash
# Preview rendered manifests
helm template tomcat-prod . \
  -f values.yaml \
  -f values/values-prod.yaml \
  > rendered.yaml

# Check rendered values
cat rendered.yaml | grep -A 5 "replicas:"
# Output: replicas: 5
```

---

## 🎓 Advanced Usage

### 1. Helm Dry-Run

Install without actually deploying:

```bash
helm install tomcat-prod . \
  -n tomcat-prod \
  --create-namespace \
  -f values.yaml \
  -f values/values-prod.yaml \
  --dry-run \
  --debug
```

**Output:** Shows what would be created without deploying

### 2. Custom Values File

Create your own values file:

**File:** `values/values-staging.yaml`
```yaml
tomcat:
  replicas: 3
  port: 8899

mysql:
  storage: 30Gi
  database: myapp_staging
```

**Install:**
```bash
helm install tomcat-staging . \
  -n tomcat-staging \
  --create-namespace \
  -f values.yaml \
  -f values/values-staging.yaml
```

### 3. Update with Different Values

```bash
# Change from prod to aut configuration
helm upgrade tomcat-prod . \
  -n tomcat-prod \
  -f values.yaml \
  -f values/values-aut.yaml
```

### 4. Rollback to Previous Version

```bash
# See history
helm history tomcat-prod -n tomcat-prod

# Rollback to previous release
helm rollback tomcat-prod 1 -n tomcat-prod
```

### 5. Get Installed Values

```bash
# See what values are actually used
helm get values tomcat-prod -n tomcat-prod

# Output:
# configMaps:
#   appName: tomcat-app
#   environment: production
#   javaInitialMemory: 1024m
#   javaMaxMemory: 2048m
```

---

## 🔐 Secrets Management in Templates

### Current Approach (Development Only)

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
stringData:
  DB_PASSWORD: {{ .Values.secrets.dbPassword }}
```

**Problem:** Passwords in values files (not secure)

### Production Approach (Recommended)

Use Sealed Secrets or External Secrets Operator:

```bash
# Install Sealed Secrets
kubectl apply -f https://github.com/bitnami-labs/sealed-secrets/releases/download/v0.18.0/controller.yaml

# Seal a secret
echo -n 'production-password' | kubectl create secret generic app-secret \
  --dry-run=client \
  --from-file=DB_PASSWORD=/dev/stdin \
  -o yaml | kubeseal -f - > values/sealed-secret-prod.yaml

# Use in Helm
helm install tomcat-prod . \
  -n tomcat-prod \
  -f values.yaml \
  -f values/values-prod.yaml \
  -f values/sealed-secret-prod.yaml
```

---

## 📊 Helm Hooks and Tests

### Add Helm Test

**File:** `templates/tests/test-connection.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: "{{ include "tomcat.fullname" . }}-test-connection"
  labels:
    {{- include "tomcat.labels" . | nindent 4 }}
  annotations:
    "helm.sh/hook": test
spec:
  containers:
    - name: wget
      image: busybox
      command: ['wget']
      args: ['tomcat-app:{{ .Values.tomcat.port }}']
  restartPolicy: Never
```

**Run Test:**
```bash
helm test tomcat-prod -n tomcat-prod
```

---

## 📈 Chart Versioning

Update `Chart.yaml` version when making changes:

```yaml
# For bug fixes
version: 0.1.1

# For new features
version: 0.2.0

# For breaking changes
version: 1.0.0
```

Follow Semantic Versioning: `MAJOR.MINOR.PATCH`

---

## 🎯 Quick Reference Commands

```bash
# Validate syntax
helm lint ./tomcat-helm

# Dry run (preview)
helm install tomcat-prod ./tomcat-helm \
  -n tomcat-prod \
  --create-namespace \
  --dry-run \
  --debug \
  -f values.yaml \
  -f values/values-prod.yaml

# Install
helm install tomcat-prod ./tomcat-helm \
  -n tomcat-prod \
  --create-namespace \
  -f values.yaml \
  -f values/values-prod.yaml

# Upgrade
helm upgrade tomcat-prod ./tomcat-helm \
  -n tomcat-prod \
  -f values.yaml \
  -f values/values-prod.yaml

# Rollback
helm rollback tomcat-prod -n tomcat-prod

# Get values
helm get values tomcat-prod -n tomcat-prod

# Get manifests
helm get manifest tomcat-prod -n tomcat-prod

# Delete
helm uninstall tomcat-prod -n tomcat-prod

# List
helm list -n tomcat-prod
```

---

## ✅ Checklist: Creating a Production-Ready Helm Chart

- [ ] Chart has proper metadata (Chart.yaml)
- [ ] Templates use dynamic values (no hardcoding)
- [ ] Conditional rendering for optional components
- [ ] Environment-specific values files created
- [ ] Resource limits defined
- [ ] Liveness and readiness probes configured
- [ ] Secrets created (using secure management)
- [ ] Init scripts/jobs for database setup
- [ ] Services exposed correctly
- [ ] PersistentVolumes configured for stateful data
- [ ] README documentation provided
- [ ] Values documented with comments
- [ ] Chart linted without errors
- [ ] Installation tested in multiple environments

---

## 🚀 Best Practices Summary

1. **Use base values.yaml for defaults** - Development configuration
2. **Create environment values files** - Production and testing overrides
3. **Never hardcode values** - Use templates for all dynamic content
4. **Use Kubernetes namespaces** - Separate environments
5. **Implement probes** - Liveness and readiness for reliability
6. **Manage secrets securely** - Use external tools, not plain YAML
7. **Version your charts** - Semantic versioning
8. **Test before deploying** - Use --dry-run
9. **Document everything** - README and value comments
10. **Monitor and log** - Track deployment issues

---

**Created:** November 25, 2025
