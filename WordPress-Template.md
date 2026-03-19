# WordPress Template

The WordPress template provides a production-ready WordPress deployment with MariaDB database, persistent storage, and security best practices. This template is perfect for blogs, content sites, and small to medium WordPress installations.

Displace **v2.0.0** ships this template as a **build-from-source** stack: WordPress is assembled in a multi-stage Dockerfile (PHP 8.3 FPM on Alpine, WordPress downloaded from wordpress.org), and MariaDB runs the official Docker Library image.

> **Template Repository**: [github.com/DisplaceTech/displace-template-wordpress](https://github.com/DisplaceTech/displace-template-wordpress)

## Overview

The WordPress template includes:

- **WordPress**: Custom build from Dockerfile (PHP 8.3, WordPress 6.9.4)
- **MariaDB**: Official MariaDB 11.5
- **Ingress**: External access configuration with SSL support
- **Secrets Management**: Secure credential handling with git-safe templates
- **Security Features**: Automatic .gitignore generation and credential separation

## Quick Start

```bash
# Create project directory
mkdir my-wordpress-site && cd my-wordpress-site

# Initialize WordPress project
displace project init wordpress

# Deploy to local cluster
displace project deploy --cluster displace-local

# Get access information
displace project info
```

## Template Structure

After initialization, you'll have:

```
my-wordpress-site/
├── README.md                           # Generated project documentation
├── Makefile                            # Build and deploy helpers
├── Dockerfile                          # Multi-stage WordPress image (PHP + wordpress.org tarball)
├── docker-compose.yaml                 # Local development stack
├── .gitignore                          # Git ignore file (protects secrets)
├── .credentials                        # Credential file (git-ignored)
├── docker/                             # Runtime config for the custom image
│   ├── nginx.conf
│   ├── supervisord.conf
│   └── wp-config.php
├── mu-plugins/                         # Must-use plugins (optional)
├── plugins/                            # Custom plugins (optional)
├── themes/                             # Custom themes (optional)
├── uploads/                            # Local uploads mirror (optional; PVC holds live uploads in-cluster)
├── manifests/                          # Kubernetes manifests
│   ├── 01-namespace.yaml               # Namespace definition
│   ├── 02-database-secret.yaml       # Database secrets (placeholders)
│   ├── 03-mariadb.yaml               # MariaDB deployment & service
│   ├── 04-wordpress.yaml             # WordPress deployment & service
│   ├── 05-ingress.yaml               # Ingress configuration
│   └── secrets/                      # Secret overrides (git-ignored)
│       └── database-secret-override.yaml
```

## Template Variables

The WordPress template uses these variables:

| Variable | Description | Default/Generated |
|----------|-------------|-------------------|
| `{{.ProjectName}}` | Project name | From directory name |
| `{{.Namespace}}` | Kubernetes namespace | Same as project name |
| `{{.Domain}}` | Hostname for the WordPress site | User-provided |
| `{{.DBRootPassword}}` | MariaDB root password | Auto-generated |
| `{{.DBPassword}}` | WordPress database password | Auto-generated |
| `{{.WordPressPassword}}` | WordPress admin password | Auto-generated |
| `{{.DBRootPasswordB64}}` | Base64 encoded root password | Auto-generated |
| `{{.DBPasswordB64}}` | Base64 encoded DB password | Auto-generated |
| `{{.PHPVersion}}` | PHP version for the WordPress image (Dockerfile build arg) | `8.3` |
| `{{.WordPressVersion}}` | WordPress version installed from wordpress.org | `6.9.4` |
| `{{.RegistryURL}}` | Optional container registry for pushed images | Empty |
| `{{.CPULimit}}` | WordPress container CPU limit | `500m` |
| `{{.MemoryLimit}}` | WordPress container memory limit | `512Mi` |
| `{{.WordPressReplicas}}` | WordPress Deployment replica count | `1` |
| `{{.WordPressStorageSize}}` | PVC size for `wp-content/uploads` | `10Gi` |
| `{{.AuthKey}}` | `WORDPRESS_AUTH_KEY` (Kubernetes secret) | Auto-generated |
| `{{.SecureAuthKey}}` | `WORDPRESS_SECURE_AUTH_KEY` | Auto-generated |
| `{{.LoggedInKey}}` | `WORDPRESS_LOGGED_IN_KEY` | Auto-generated |
| `{{.NonceKey}}` | `WORDPRESS_NONCE_KEY` | Auto-generated |
| `{{.AuthSalt}}` | `WORDPRESS_AUTH_SALT` | Auto-generated |
| `{{.SecureAuthSalt}}` | `WORDPRESS_SECURE_AUTH_SALT` | Auto-generated |
| `{{.LoggedInSalt}}` | `WORDPRESS_LOGGED_IN_SALT` | Auto-generated |
| `{{.NonceSalt}}` | `WORDPRESS_NONCE_SALT` | Auto-generated |

In `kubectl` examples below, replace `<project>` with your `ProjectName` (for example `my-wordpress-site`). Manifests and services use that prefix (for example `my-wordpress-site-wordpress`, `my-wordpress-site-mariadb`).

## Components

### WordPress Application

**Container image**: Not a public prebuilt tag. The template generates a **Dockerfile** that performs a multi-stage build: PHP 8.3 FPM on Alpine, with WordPress (default **6.9.4**) fetched from **wordpress.org**. You build the image locally (or push to a registry using `{{.RegistryURL}}` when configured); the Deployment references that built image (for example `{{.ProjectName}}:latest` for local clusters).

Features:
- **Persistent Storage**: Uploads stored on a dedicated PVC under `wp-content/uploads`
- **Health Checks**: Readiness and liveness probes configured
- **Resource Limits**: Defined CPU and memory limits
- **Security Context**: Hardened pod defaults for the custom image

**Configuration** (values come from a Kubernetes `Secret` mounted via `envFrom`, not inline in the Deployment for database credentials and salts):

```yaml
# Kubernetes secret keys (stringData) — consumed as environment variables
WORDPRESS_DATABASE_HOST: <project>-mariadb
WORDPRESS_DATABASE_NAME: wordpress
WORDPRESS_DATABASE_USER: wordpress
WORDPRESS_DATABASE_PASSWORD: <from generated password>
WORDPRESS_AUTH_KEY: <generated>
WORDPRESS_SECURE_AUTH_KEY: <generated>
WORDPRESS_LOGGED_IN_KEY: <generated>
WORDPRESS_NONCE_KEY: <generated>
WORDPRESS_AUTH_SALT: <generated>
WORDPRESS_SECURE_AUTH_SALT: <generated>
WORDPRESS_LOGGED_IN_SALT: <generated>
WORDPRESS_NONCE_SALT: <generated>
```

The Deployment may set additional non-secret variables (for example `WORDPRESS_ENV`). To pin a public URL after you have a real domain, set `WORDPRESS_HOME` and `WORDPRESS_SITEURL` on the Deployment or extend the secret (see comments in `manifests/04-wordpress.yaml`).

### MariaDB Database

**Container Image**: `docker.io/library/mariadb:11.5`

Features:
- **Persistent Storage**: Database data stored on persistent volume
- **Secure Configuration**: Generated passwords and proper user setup
- **Health Checks**: `healthcheck.sh` probes supplied with the official image
- **Backup Ready**: Volume configuration supports backup strategies

**Configuration** (official Docker Library variable names):

```yaml
# Environment variables
MYSQL_ROOT_PASSWORD: <from secret>
MYSQL_USER: wordpress
MYSQL_PASSWORD: <from secret>
MYSQL_DATABASE: wordpress
```

### Persistent Storage

**WordPress Storage**:
- **Document root**: `/var/www/html` (inside the custom WordPress image)
- **PVC mount**: `/var/www/html/wp-content/uploads` (persistent uploads)
- **Size**: Configurable via `{{.WordPressStorageSize}}` (default `10Gi`)
- **Access Mode**: ReadWriteOnce
- **Contains**: Media uploads; themes, plugins, and core files ship in the image with optional local `themes/`, `plugins/`, and `mu-plugins/` directories for development workflows

**Database Storage**:
- **Mount Path**: `/var/lib/mysql`
- **Size**: `8Gi` by default in `manifests/03-mariadb.yaml`
- **Access Mode**: ReadWriteOnce
- **Contains**: MariaDB data files

### Ingress Configuration

**Default Configuration**:
```yaml
# Host configuration (replace <project> with ProjectName, e.g. my-wordpress-site)
hosts:
  - host: <project>.local
    paths:
      - path: /
        pathType: Prefix
```

**SSL/TLS**:
- Supports TLS termination
- Certificate management via cert-manager (if available)
- HTTP to HTTPS redirect

## Security Features

### Git Safety

The template automatically generates `.gitignore` to protect:
- `.credentials` file containing passwords
- `manifests/secrets/` directory with override files
- Temporary files and logs

### Credential Management

**Secure Password Generation**:
- YAML-safe character sets
- Sufficient entropy (20+ characters)
- No special characters that break YAML parsing

**Credential Storage**:
```bash
# .credentials file format (git-ignored)
DB_ROOT_PASSWORD=YourSecurePassword123
DB_PASSWORD=WordPressDBPassword456
WORDPRESS_PASSWORD=AdminPassword789
```

**Environment Variable Format**:
All credentials are available as shell environment variables for easy automation and CI/CD integration.

### Kubernetes Security

**Pod Security Standards**:
- Non-root user execution
- Read-only root filesystem where possible
- Security context restrictions
- Capability dropping

**Network Policies** (if enabled):
- Database access restricted to WordPress pods
- External access only via ingress

## Customization

### WordPress Configuration

**Custom WordPress Settings**:
```bash
# Database credentials and security keys live in the Secret referenced by manifests/04-wordpress.yaml
# For site URL after DNS is ready, set on the Deployment or secret, for example:
#   kubectl set env deploy/<project>-wordpress \
#     WORDPRESS_HOME=https://example.com WORDPRESS_SITEURL=https://example.com
```

**Plugins and Themes**:
- Use the generated `plugins/`, `themes/`, and `mu-plugins/` directories during development
- Production uploads persist on the PVC under `wp-content/uploads`
- Rebuild the image when baking custom code into the container

### Database Configuration

**Custom Database Settings**:
```bash
# Edit MariaDB environment in manifests/03-mariadb.yaml
# The official image uses MYSQL_* variables; extend with a ConfigMap or command
# if you need custom mysqld options
```

### Resource Allocation

**WordPress Resources**:
```yaml
resources:
  limits:
    memory: 512Mi
    cpu: 500m
  requests:
    memory: 256Mi
    cpu: 100m
```

**MariaDB Resources**:
```yaml
resources:
  limits:
    memory: 512Mi
    cpu: 300m
  requests:
    memory: 256Mi
    cpu: 100m
```

### Custom Domain Configuration

**Local Development**:
Applications are automatically accessible via wildcard DNS:
- `http://wordpress.local.displace.tech`
- `http://my-custom-domain.local.displace.tech`

**Production Deployment**:
```yaml
# Update manifests/05-ingress.yaml
spec:
  rules:
  - host: www.mydomain.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: <project>-wordpress
            port:
              number: 80
```

## Deployment

### Local Development

```bash
# Deploy to local k3d cluster
displace project deploy --cluster displace-local

# Port forward for direct access (replace <project> with your ProjectName)
kubectl port-forward service/<project>-wordpress 8080:80

# Access site at http://my-wordpress-site.local.displace.tech
# Or via port forward at http://localhost:8080
```

### Production Deployment

```bash
# Create production cluster
displace cluster create production --provider aws

# Deploy to production
displace project deploy --cluster production

# Configure DNS to point to cluster ingress
# Access via configured domain
```

## Accessing Your WordPress Site

### Initial Setup

1. **Access WordPress**:
   - Local: http://my-wordpress-site.local.displace.tech (automatic)
   - Local via port forward: http://localhost:8080
   - Production: http://your-configured-domain.com

2. **Admin Credentials**:
   ```bash
   # Username: admin (default)
   # Password: Check .credentials file
   grep WORDPRESS_PASSWORD .credentials
   ```

3. **Complete WordPress Setup**:
   - Choose site language
   - Configure permalinks
   - Install desired themes/plugins

### WordPress Admin

**Admin Panel**: 
- Local: `http://my-wordpress-site.local.displace.tech/wp-admin/`
- Production: `http://your-site.com/wp-admin/`

**Database Access** (if needed):
```bash
# Port forward to MariaDB (replace <project> with your ProjectName)
kubectl port-forward service/<project>-mariadb 3306:3306

# Connect with credentials from .credentials file
mysql -h 127.0.0.1 -u wordpress -p wordpress
```

## Monitoring and Maintenance

### Health Checks

**WordPress Health**:
```bash
# Check pod status
kubectl get pods -l app.kubernetes.io/component=wordpress

# Check application logs
kubectl logs -l app.kubernetes.io/component=wordpress

# Test HTTP endpoints
curl -I http://your-site.com/wp-admin/install.php
```

**Database Health**:
```bash
# Check MariaDB status
kubectl get pods -l app.kubernetes.io/component=database

# Check database logs
kubectl logs -l app.kubernetes.io/component=database

# Official image probes use healthcheck.sh --connect (readiness) and
# healthcheck.sh --connect --innodb_initialized (liveness)

# Test database connection (replace <project> with your ProjectName)
kubectl exec -it deployment/<project>-mariadb -- mariadb -u wordpress -p
```

### Backup Strategies

**Volume Snapshots**:
```bash
# Create persistent volume snapshots
kubectl create volumesnapshot wordpress-backup \
  --source-pvc=<project>-wordpress-uploads

kubectl create volumesnapshot mariadb-backup \
  --source-pvc=<project>-mariadb-data
```

**Database Dumps**:
```bash
# Create database backup
kubectl exec deployment/<project>-mariadb -- mysqldump \
  -u wordpress -p<password> wordpress > backup.sql
```

### Performance Optimization

**WordPress Optimization**:
- Install caching plugins (W3 Total Cache, WP Rocket)
- Optimize images and media
- Use CDN for static content
- Enable gzip compression

**Database Optimization**:
- Regular database cleanup
- Query optimization
- Index optimization
- Connection pooling

## Troubleshooting

### Common Issues

**WordPress won't start**:
```bash
# Check pod events
kubectl describe pod <wordpress-pod-name>

# Check persistent volume status
kubectl get pv,pvc

# Verify database connectivity (replace <project> with your ProjectName)
kubectl exec -it deployment/<project>-wordpress -- nc -zv <project>-mariadb 3306
```

**Database connection failed**:
```bash
# Check MariaDB pod status
kubectl get pods -l app.kubernetes.io/component=database

# Verify secrets are properly created (MariaDB credentials secret)
kubectl get secret <project>-mariadb -o yaml

# Check service resolution
kubectl exec -it deployment/<project>-wordpress -- nslookup <project>-mariadb
```

**Ingress not working**:
```bash
# Check ingress controller
kubectl get pods -n ingress-nginx

# Check ingress resource
kubectl describe ingress <project>-wordpress

# Test service accessibility
kubectl port-forward service/<project>-wordpress 8080:80
```

### Performance Issues

**Slow loading**:
- Check resource limits and usage
- Monitor database query performance
- Verify persistent volume performance
- Consider upgrading storage class

**High memory usage**:
- Adjust WordPress memory limits
- Optimize plugins and themes
- Consider horizontal pod autoscaling

## Advanced Features

### Multi-Site Configuration

For WordPress multisite networks:
```bash
# Enable multisite in wp-config.php
# Configure domain mapping
# Update ingress for multiple domains
```

### SSL/TLS with cert-manager

```yaml
# Add to ingress manifest
metadata:
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  tls:
  - hosts:
    - your-domain.com
    secretName: wordpress-tls
```

### Horizontal Pod Autoscaling

```yaml
# HPA configuration for WordPress
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: wordpress-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: <project>-wordpress
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

---

**Related Documentation:**
- [Application Templates](Templates) - Overview of all templates
- [Quick Start Guide](Quick-Start) - Getting started with WordPress
- [Local Providers](Local-Providers) - Local WordPress development
- [Cloud Providers](Cloud-Providers) - Production WordPress hosting
