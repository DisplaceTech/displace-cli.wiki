# Docker to Kubernetes Migration Guide

This guide helps developers transition from Docker Compose to Kubernetes deployments using Displace. Whether you're migrating an existing application or learning Kubernetes concepts, this guide maps familiar Docker patterns to their Kubernetes equivalents.

## Why Migrate?

```mermaid
flowchart LR
    subgraph docker["Docker Compose"]
        dc_simple["Simple Setup"]
        dc_local["Local Only"]
        dc_single["Single Host"]
    end

    subgraph k8s["Kubernetes"]
        k8s_scale["Auto-scaling"]
        k8s_cloud["Multi-cloud"]
        k8s_ha["High Availability"]
        k8s_prod["Production Ready"]
    end

    docker -->|"Grow"| k8s
```

| Docker Compose | Kubernetes |
|----------------|------------|
| Great for development | Great for production |
| Single-host deployment | Multi-node clusters |
| Manual scaling | Auto-scaling |
| Simple networking | Service mesh capable |
| Local development | Cloud-native deployment |

**The good news:** Displace makes Kubernetes feel as simple as Docker Compose.

---

## Concept Mapping

### Services → Deployments + Services

**Docker Compose:**
```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
```

**Kubernetes equivalent:**
```yaml
# Deployment (manages pods)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        image: nginx:alpine
        ports:
        - containerPort: 80
---
# Service (exposes pods)
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 80
```

```mermaid
flowchart LR
    subgraph compose["Docker Compose"]
        service["service: web"]
    end

    subgraph k8s["Kubernetes"]
        deploy["Deployment"]
        svc["Service"]
        pods["Pods (replicas)"]
    end

    service --> deploy
    service --> svc
    deploy --> pods
```

### Volumes → PersistentVolumeClaims

**Docker Compose:**
```yaml
services:
  db:
    image: mysql:8.0
    volumes:
      - db_data:/var/lib/mysql

volumes:
  db_data:
```

**Kubernetes equivalent:**
```yaml
# PersistentVolumeClaim
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-data
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
---
# In Deployment
spec:
  template:
    spec:
      containers:
      - name: db
        image: mysql:8.0
        volumeMounts:
        - name: db-storage
          mountPath: /var/lib/mysql
      volumes:
      - name: db-storage
        persistentVolumeClaim:
          claimName: db-data
```

### Environment Variables → ConfigMaps + Secrets

**Docker Compose:**
```yaml
services:
  app:
    image: myapp
    environment:
      - APP_ENV=production
      - APP_DEBUG=false
      - DB_PASSWORD=secret123
```

**Kubernetes equivalent:**
```yaml
# ConfigMap (non-sensitive)
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: production
  APP_DEBUG: "false"
---
# Secret (sensitive)
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
stringData:
  DB_PASSWORD: secret123
---
# In Deployment
spec:
  template:
    spec:
      containers:
      - name: app
        image: myapp
        envFrom:
        - configMapRef:
            name: app-config
        - secretRef:
            name: app-secrets
```

### Ports → Ingress

**Docker Compose:**
```yaml
services:
  web:
    ports:
      - "80:80"
      - "443:443"
```

**Kubernetes equivalent:**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - myapp.example.com
    secretName: myapp-tls
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 80
```

### depends_on → Init Containers

**Docker Compose:**
```yaml
services:
  app:
    depends_on:
      - db
  db:
    image: mysql:8.0
```

**Kubernetes equivalent:**
```yaml
spec:
  template:
    spec:
      initContainers:
      - name: wait-for-db
        image: busybox
        command: ['sh', '-c',
          'until nc -z db-service 3306; do sleep 2; done']
      containers:
      - name: app
        image: myapp
```

---

## Quick Reference Table

| Docker Compose | Kubernetes | Purpose |
|----------------|------------|---------|
| `services:` | Deployment + Service | Define applications |
| `image:` | `spec.containers[].image` | Container image |
| `ports:` | Service + Ingress | Network exposure |
| `volumes:` | PersistentVolumeClaim | Persistent storage |
| `environment:` | ConfigMap + Secret | Configuration |
| `depends_on:` | Init Containers | Startup ordering |
| `networks:` | NetworkPolicy | Network isolation |
| `deploy.replicas:` | `spec.replicas` | Scaling |
| `healthcheck:` | `livenessProbe` / `readinessProbe` | Health monitoring |
| `restart:` | `restartPolicy` | Failure handling |

---

## Step-by-Step Migration

### Example: Migrating a Laravel + MySQL Application

Let's migrate a typical Docker Compose Laravel setup to Kubernetes.

**Starting Docker Compose:**
```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "8080:80"
    environment:
      - APP_ENV=production
      - DB_HOST=db
      - DB_PASSWORD=${DB_PASSWORD}
    volumes:
      - ./storage:/var/www/html/storage
    depends_on:
      - db

  db:
    image: mysql:8.0
    environment:
      - MYSQL_ROOT_PASSWORD=${DB_ROOT_PASSWORD}
      - MYSQL_DATABASE=laravel
      - MYSQL_PASSWORD=${DB_PASSWORD}
    volumes:
      - db_data:/var/lib/mysql

volumes:
  db_data:
```

### Migration with Displace

**Step 1: Initialize a Displace project**
```bash
mkdir my-laravel-app && cd my-laravel-app
displace project init laravel
```

**Step 2: Copy your application**
```bash
cp -r /path/to/your/laravel-app/* src/
```

**Step 3: Build and deploy**
```bash
make build
make deploy
```

That's it! Displace generates all the Kubernetes manifests automatically.

### What Displace Creates

```
manifests/
├── 01-namespace.yaml      # Isolated namespace
├── 02-database-secret.yaml # DB credentials (Secret)
├── 03-mysql.yaml          # MySQL Deployment + Service + PVC
├── 04-laravel.yaml        # Laravel Deployment + PVC
├── 05-service.yaml        # Laravel Service
└── 06-ingress.yaml        # Ingress with TLS
```

---

## Common Gotchas

### 1. localhost Doesn't Work

**Docker Compose:** Services communicate via service names on a shared network.

**Kubernetes:** Same concept, but use Kubernetes Service names.

```yaml
# Docker Compose
DB_HOST: db

# Kubernetes (same!)
DB_HOST: db-service   # or just 'db' if service is named 'db'
```

### 2. Persistent Storage Needs Claims

**Docker Compose:** Volumes are created automatically.

**Kubernetes:** You must define PersistentVolumeClaims.

```yaml
# This won't work in Kubernetes
volumes:
  - db_data:/var/lib/mysql

# You need a PVC
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-data
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 10Gi
```

### 3. Secrets Must Be Base64 Encoded

**Docker Compose:** Plain text in `.env` file.

**Kubernetes:** Secrets must be base64 encoded (or use `stringData`).

```yaml
# Using stringData (auto-encodes)
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
type: Opaque
stringData:
  DB_PASSWORD: mypassword    # Plain text OK here
```

### 4. No Automatic Restart on Config Changes

**Docker Compose:** Restart picks up new environment variables.

**Kubernetes:** You must restart deployments manually or use tricks:

```bash
# Force restart
kubectl rollout restart deployment/myapp

# Or add annotation that changes
kubectl patch deployment myapp -p \
  '{"spec":{"template":{"metadata":{"annotations":{"restart":"'$(date +%s)'"}}}}}'
```

### 5. Build Happens Separately

**Docker Compose:** `docker-compose build` builds in place.

**Kubernetes:** Build images separately, push to registry, then deploy.

```bash
# Displace handles this:
make build    # Builds image
make push     # Pushes to registry
make deploy   # Deploys to cluster

# Or all at once:
make build push deploy
```

### 6. Port Forwarding for Local Access

**Docker Compose:** Ports are directly mapped to localhost.

**Kubernetes:** Use port-forward for local access (or Ingress for domains).

```bash
# Access your app locally
kubectl port-forward svc/myapp-service 8080:80
# Visit http://localhost:8080

# Or use Displace's local domain
# http://myapp.local.displace.tech
```

---

## When to Use Each

### Use Docker Compose When:

- Rapid local prototyping
- Single-developer projects
- CI/CD pipeline testing
- Learning container basics
- Simple applications without scaling needs

### Use Kubernetes When:

- Production deployments
- Multi-environment needs (dev/staging/prod)
- Auto-scaling requirements
- High availability needed
- Team collaboration
- Cloud-native architecture

### Use Both!

The best workflow often uses both:

```mermaid
flowchart LR
    dev["Local Dev<br/>(docker-compose)"]
    test["Testing<br/>(K8s local)"]
    staging["Staging<br/>(K8s cloud)"]
    prod["Production<br/>(K8s cloud)"]

    dev -->|"make dev"| test
    test -->|"displace project deploy"| staging
    staging -->|"Promote"| prod
```

**Recommended workflow:**
1. **Development:** `docker-compose` for fast iteration
2. **Local K8s testing:** `displace project deploy --cluster displace-local`
3. **Staging/Production:** `displace project deploy --cluster production`

---

## Migration Checklist

Before migrating, verify:

- [ ] Application runs correctly in Docker Compose
- [ ] All environment variables documented
- [ ] Volume mounts identified
- [ ] External service dependencies listed
- [ ] Health check endpoints available
- [ ] Logs output to stdout/stderr

During migration:

- [ ] Create Displace project from template
- [ ] Copy application code to src/
- [ ] Update environment configuration
- [ ] Test with local k3d cluster
- [ ] Verify persistent storage
- [ ] Test database connectivity
- [ ] Verify ingress/networking

After migration:

- [ ] Run integration tests
- [ ] Verify monitoring/logging
- [ ] Document deployment process
- [ ] Set up CI/CD pipeline
- [ ] Configure auto-scaling (if needed)

---

## Related Documentation

- [Getting Started](Getting-Started) - Initial Displace setup
- [Laravel Template](Laravel-Template) - Laravel-specific deployment
- [WordPress Template](WordPress-Template) - WordPress-specific deployment
- [Dev Mode](Dev-Mode) - Live development workflow
- [Local Providers](Local-Providers) - k3d local cluster setup
- [Cloud Providers](Cloud-Providers) - Production deployment
