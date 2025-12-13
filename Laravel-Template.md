# Laravel Template

> **Status**: Coming Soon
>
> The Laravel template is currently under development. This page will be updated with full documentation once the template is released.

## Overview

The Laravel template will provide a production-ready deployment for Laravel PHP applications on Kubernetes. It will include all the components needed to run modern Laravel applications at scale.

## Planned Features

- **PHP-FPM**: Optimized PHP runtime with Laravel-specific configuration
- **Database Support**: MySQL or PostgreSQL backend with persistent storage
- **Redis**: For caching, sessions, and queue management
- **Queue Workers**: Horizon or standard queue worker deployment
- **Scheduler**: Laravel task scheduling via cron
- **Automatic Migrations**: Database migrations during deployment
- **Environment Management**: Secure handling of environment variables

## Expected Components

```
my-laravel-app/
├── README.md                         # Generated project documentation
├── .gitignore                        # Git ignore file
├── .credentials                      # Credential file (git-ignored)
├── Dockerfile                        # Multi-stage PHP-FPM build
├── manifests/                        # Kubernetes manifests
│   ├── 01-namespace.yaml
│   ├── 02-secrets.yaml
│   ├── 03-database.yaml              # MySQL/PostgreSQL
│   ├── 04-redis.yaml                 # Redis cache/queue
│   ├── 05-app.yaml                   # PHP-FPM deployment
│   ├── 06-worker.yaml                # Queue workers
│   ├── 07-scheduler.yaml             # Cron scheduler
│   ├── 08-service.yaml
│   └── 09-ingress.yaml
└── docker/                           # Docker configuration
    ├── php.ini
    └── nginx.conf
```

## Quick Start (Preview)

Once available, the Laravel template will be initialized with:

```bash
# Create project directory
mkdir my-laravel-app && cd my-laravel-app

# Initialize Laravel project
displace project init laravel

# Deploy to local cluster
displace project deploy --cluster local
```

## Stay Updated

To get notified when the Laravel template is available:

- Follow the [Displace CLI repository](https://github.com/DisplaceTech/displace-cli)
- Contact [info@displace.tech](mailto:info@displace.tech) for updates

---

**Related Documentation:**
- [Application Templates](Templates) - Overview of all templates
- [WordPress Template](WordPress-Template) - Similar full-stack deployment
- [Static Site Template](Static-Site-Template) - Simpler deployment pattern
