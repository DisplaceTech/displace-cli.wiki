# Laravel Template

The Laravel template provides a production-ready deployment for Laravel PHP applications on Kubernetes. It includes everything needed to run modern Laravel applications at scale with database, caching, and queue support.

> **Template Repository**: [github.com/DisplaceTech/displace-template-laravel](https://github.com/DisplaceTech/displace-template-laravel)

## Overview

The Laravel template includes:

- **PHP-FPM + Nginx**: Standard Laravel production setup with supervisord
- **MySQL Database**: Persistent data storage with backup/restore
- **Multi-stage Docker Build**: Optimized images with Composer and Node.js (Vite)
- **Kubernetes Manifests**: Production-ready deployment without Helm complexity
- **Automatic HTTPS**: SSL certificates via cert-manager and Let's Encrypt
- **Artisan Integration**: Run Laravel commands directly on deployed pods
- **Local Development**: docker-compose for consistent local environment
- **Built-in Monitoring**: Health checks, resource limits, and observability

## Quick Start

```bash
# Create project directory
mkdir my-laravel-app && cd my-laravel-app

# Initialize Laravel project
displace project init laravel

# You'll be prompted for:
# - Project name (e.g., "my-app")
# - Kubernetes namespace (defaults to project name)
# - Domain name (e.g., "app.example.com")

# Add your Laravel application
cp -r /path/to/your/laravel-app/* src/
# Or create a new Laravel app:
# composer create-project laravel/laravel src

# Build and deploy
make build
make deploy

# Run migrations
make migrate

# Access your application
make port-forward
# Visit http://localhost:8080
```

## Template Structure

After initialization, you'll have:

```
my-laravel-app/
├── README.md                           # Generated project documentation
├── .gitignore                          # Git ignore file
├── .credentials                        # Credential file (git-ignored)
├── Dockerfile                          # Multi-stage PHP build
├── Makefile                            # Cross-platform commands
├── docker-compose.yaml                 # Local development setup
├── docker/                             # Docker configuration
│   ├── nginx.conf                      # Nginx configuration
│   ├── php.ini                         # PHP configuration
│   └── supervisord.conf                # Process manager config
├── src/                                # Your Laravel application goes here
├── manifests/                          # Kubernetes manifests
│   ├── 01-namespace.yaml               # Namespace definition
│   ├── 02-database-secret.yaml         # Database credentials
│   ├── 03-mysql.yaml                   # MySQL deployment & service
│   ├── 04-laravel.yaml                 # Laravel deployment
│   ├── 05-service.yaml                 # Service definition
│   └── 06-ingress.yaml                 # Ingress with SSL
```

## Template Variables

### Required Variables

| Variable | Description | Generated |
|----------|-------------|-----------|
| `{{.ProjectName}}` | Project identifier | User input |
| `{{.Namespace}}` | Kubernetes namespace | Defaults to project name |
| `{{.Domain}}` | Application domain | User input |
| `{{.AppKey}}` | Laravel APP_KEY | Auto-generated (base64) |
| `{{.DBPassword}}` | MySQL password | Auto-generated |

### Optional Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `{{.ProjectDisplayName}}` | Project name | Human-readable name |
| `{{.PHPVersion}}` | `8.3` | PHP version (8.2, 8.3) |
| `{{.LaravelReplicas}}` | `2` | Number of Laravel pods |
| `{{.AppStorageSize}}` | `5Gi` | Laravel storage PVC size |
| `{{.DBStorageSize}}` | `10Gi` | MySQL PVC size |
| `{{.IngressClass}}` | `nginx` | Ingress controller class |
| `{{.CertIssuer}}` | `letsencrypt-prod` | Cert-manager issuer |
| `{{.MemoryLimit}}` | `512Mi` | Container memory limit |
| `{{.CPULimit}}` | `500m` | Container CPU limit |

## Available Commands

The generated Makefile includes comprehensive commands for development and operations.

### Development

| Command | Description |
|---------|-------------|
| `make build` | Build Docker image locally |
| `make dev` | Start local development with docker-compose |
| `make dev-down` | Stop local development environment |
| `make dev-logs` | View local development logs |

### Deployment

| Command | Description |
|---------|-------------|
| `make deploy` | Deploy Laravel to Kubernetes |
| `make destroy` | Remove deployment from cluster |
| `make status` | Check deployment status |

### Monitoring

| Command | Description |
|---------|-------------|
| `make logs` | View Laravel application logs |
| `make logs-db` | View MySQL database logs |
| `make events` | View recent Kubernetes events |

### Access

| Command | Description |
|---------|-------------|
| `make shell` | Access Laravel pod shell |
| `make shell-db` | Access MySQL pod shell |
| `make mysql` | Connect to MySQL CLI |
| `make port-forward` | Forward local port to Laravel |
| `make open` | Open Laravel in browser |

### Laravel/Artisan Commands

| Command | Description |
|---------|-------------|
| `make artisan CMD='...'` | Run any artisan command |
| `make migrate` | Run database migrations |
| `make migrate-fresh` | Fresh migration with seeds |
| `make tinker` | Open Laravel Tinker REPL |
| `make cache-clear` | Clear all Laravel caches |
| `make optimize` | Optimize for production |

### Database Management

| Command | Description |
|---------|-------------|
| `make backup-db` | Backup database to local file |
| `make restore-db FILE=...` | Restore database from backup |

### Scaling & Utilities

| Command | Description |
|---------|-------------|
| `make scale REPLICAS=N` | Scale Laravel replicas |
| `make validate` | Validate Kubernetes manifests |
| `make info` | Display project information |

## Components

### Laravel Application

**Container Stack**:
- PHP 8.3-FPM (Alpine-based)
- Nginx (reverse proxy)
- Supervisord (process manager)

**Features**:
- **Persistent Storage**: Laravel storage directory on PVC
- **Health Checks**: Readiness and liveness probes configured
- **Resource Limits**: Defined CPU and memory limits
- **Security Context**: Runs with appropriate permissions
- **Auto-scaling Ready**: Supports multiple replicas

### MySQL Database

**Container Image**: `mysql:8.0`

**Features**:
- **Persistent Storage**: Database data on dedicated PVC (10Gi default)
- **Secure Configuration**: Generated passwords
- **Health Checks**: MySQL health monitoring
- **Backup Ready**: Easy mysqldump integration

### Docker Build Process

The multi-stage Dockerfile optimizes the final image:

1. **Composer Stage**: Install PHP dependencies
2. **Node Stage**: Build frontend assets with Vite (if package.json exists)
3. **Production Stage**: PHP-FPM + Nginx with supervisord

```dockerfile
# Stage 1: Composer dependencies
FROM composer:latest AS composer
COPY src/composer.* ./
RUN composer install --no-dev --optimize-autoloader

# Stage 2: Node/Vite assets (if applicable)
FROM node:20-alpine AS node
COPY src/package*.json ./
RUN npm ci && npm run build

# Stage 3: Production image
FROM php:8.3-fpm-alpine
# ... PHP extensions, Nginx, supervisord
```

## Local Development

### Using docker-compose

Start a local development environment that mirrors production:

```bash
# Start all services (Laravel + MySQL)
make dev

# Laravel available at http://localhost:8080
# MySQL available at localhost:3306

# View logs
make dev-logs

# Stop environment
make dev-down
```

### Hot Reloading

For local development with hot reloading:

```bash
# Start docker-compose in background
make dev

# In another terminal, run Vite dev server
cd src && npm run dev
```

## Deployment

### Local Cluster

```bash
# Deploy to local k3d cluster
displace project deploy --cluster local

# Run migrations
make migrate

# Access via port forward
make port-forward
# Visit http://localhost:8080

# Or via local domain
# http://my-app.local.displace.tech
```

### Production Deployment

```bash
# Create production cluster
displace cluster create production --provider aws

# Deploy to production
displace project deploy --cluster production

# Run migrations
make migrate

# Configure DNS to point to cluster ingress
# Access via your configured domain with HTTPS
```

## Running Artisan Commands

Execute any Laravel Artisan command on the deployed application:

```bash
# Run migrations
make migrate

# Run with seeding
make migrate-fresh

# Custom artisan commands
make artisan CMD='queue:work --timeout=60'
make artisan CMD='schedule:run'
make artisan CMD='config:cache'
make artisan CMD='route:cache'
make artisan CMD='view:cache'

# Open Tinker REPL
make tinker

# Clear caches
make cache-clear

# Optimize for production
make optimize
```

## Database Operations

### Backup Database

```bash
# Create backup
make backup-db

# Backup saved to: backups/YYYY-MM-DD-HHMMSS.sql
```

### Restore Database

```bash
# Restore from backup
make restore-db FILE=backups/2024-01-15-143022.sql
```

### Direct MySQL Access

```bash
# Open MySQL CLI
make mysql

# You'll be connected to the wordpress database
# Use credentials from .credentials file
```

## Scaling

### Horizontal Scaling

```bash
# Scale to 5 replicas
make scale REPLICAS=5

# Scale back down
make scale REPLICAS=2
```

### Resource Adjustment

Edit `manifests/04-laravel.yaml` to adjust resources:

```yaml
resources:
  limits:
    memory: 1Gi      # Increase for larger applications
    cpu: 1000m
  requests:
    memory: 512Mi
    cpu: 250m
```

## Security Features

### Git Safety
- Automatic `.gitignore` generation protects sensitive files
- Separate credential files (`.credentials`) excluded from version control
- APP_KEY and database passwords securely generated

### Container Security
- Non-root containers where possible
- Resource limits and security contexts
- Read-only root filesystems where applicable
- Health checks and liveness probes

### Network Security
- Automatic HTTPS with cert-manager
- Security headers in Nginx configuration
- Internal cluster communication only
- Database not exposed externally

## Customization

### PHP Configuration

Edit `docker/php.ini` to customize PHP settings:

```ini
; Increase memory limit for large applications
memory_limit = 256M

; Upload settings
upload_max_filesize = 50M
post_max_size = 50M

; OPcache settings for production
opcache.enable=1
opcache.memory_consumption=128
opcache.max_accelerated_files=10000
```

### Nginx Configuration

Edit `docker/nginx.conf` for web server customization:

```nginx
# Add custom headers
add_header X-Frame-Options "SAMEORIGIN";
add_header X-Content-Type-Options "nosniff";

# Increase client body size
client_max_body_size 50M;
```

### Environment Variables

Laravel environment variables are set in the Kubernetes deployment. Edit `manifests/04-laravel.yaml`:

```yaml
env:
  - name: APP_ENV
    value: production
  - name: APP_DEBUG
    value: "false"
  - name: LOG_CHANNEL
    value: stderr
  - name: QUEUE_CONNECTION
    value: database
```

## Troubleshooting

### Pods Not Starting

```bash
# Check pod status
make status

# View detailed events
make events

# Check application logs
make logs
```

**Common causes:**
- Image pull failures (check registry credentials)
- Resource constraints (increase limits)
- Database connection issues

### Database Connection Issues

```bash
# Check MySQL is running
make logs-db

# Test connection
make mysql

# Verify secret is correct
kubectl get secret -n [namespace] database-secret -o yaml
```

### Artisan Commands Failing

```bash
# Access shell and debug
make shell

# Check PHP version
php -v

# Check Laravel version
php artisan --version

# Try running artisan directly
php artisan migrate --force
```

### Asset Compilation Issues

```bash
# Rebuild image (clears cache)
make build

# Check if package.json exists
ls src/package.json

# Check Vite config
cat src/vite.config.js
```

### Permission Issues

```bash
# Access shell
make shell

# Fix storage permissions
chmod -R 775 storage bootstrap/cache
chown -R www-data:www-data storage bootstrap/cache
```

## Queue Workers

For Laravel queue processing, add a separate deployment or use supervisord:

### Using Supervisord (Default)

Edit `docker/supervisord.conf` to add queue worker:

```ini
[program:laravel-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/html/artisan queue:work --sleep=3 --tries=3 --max-time=3600
autostart=true
autorestart=true
numprocs=2
redirect_stderr=true
stdout_logfile=/var/www/html/storage/logs/worker.log
```

## Scheduler (Cron)

For Laravel task scheduling, add to `docker/supervisord.conf`:

```ini
[program:laravel-scheduler]
command=/bin/sh -c "while [ true ]; do php /var/www/html/artisan schedule:run --verbose --no-interaction; sleep 60; done"
autostart=true
autorestart=true
redirect_stderr=true
stdout_logfile=/var/www/html/storage/logs/scheduler.log
```

## Requirements

- **Kubernetes**: 1.20+
- **Docker**: 20.10+
- **kubectl**: For cluster access
- **Optional**: composer, npm for local development

---

**Related Documentation:**
- [Application Templates](Templates) - Overview of all templates
- [WordPress Template](WordPress-Template) - Similar database-backed deployment
- [Static Site Template](Static-Site-Template) - Simpler deployment pattern
- [Quick Start Guide](Quick-Start) - Getting started with Displace
- [Cloud Providers](Cloud-Providers) - Production deployment options
