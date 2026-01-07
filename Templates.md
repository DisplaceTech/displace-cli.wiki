# Application Templates

Application templates provide pre-built, production-ready deployment configurations for common use cases. These templates include all necessary Kubernetes manifests, configurations, and security settings to get your applications running quickly and safely.

## Overview

```mermaid
flowchart LR
    subgraph templates["Available Templates"]
        static["static<br/>Static Sites"]
        php["simplephp<br/>PHP Apps"]
        wp["wordpress<br/>CMS"]
        laravel["laravel<br/>Framework"]
    end

    subgraph workflow["Template Workflow"]
        init["displace project init"] --> config["Configure Variables"]
        config --> generate["Generate Project"]
        generate --> deploy["displace project deploy"]
    end

    templates --> init
```

Displace templates solve the "blank page" problem by providing:

- **Production-Ready Configurations**: Tested and optimized for real-world use
- **Security Best Practices**: Built-in security configurations and secrets management
- **Monitoring Integration**: Pre-configured observability and logging
- **Scalability**: Designed for horizontal scaling and high availability
- **Customization**: Easy to modify and extend for specific needs

## Template System

### Template Structure

Each template includes:

```
template/
├── template.yaml          # Template metadata and variables
├── README.md.tmpl         # Project documentation template  
├── .gitignore.tmpl        # Git ignore rules
├── .credentials.tmpl      # Credential file template (git-ignored)
├── manifests/             # Kubernetes manifests
│   ├── namespace.yaml.tmpl
│   ├── secrets.yaml.tmpl
│   ├── deployment.yaml.tmpl
│   └── service.yaml.tmpl
└── secrets/               # Secret overrides (git-ignored)
    └── overrides.yaml.tmpl
```

### Template Variables

Templates use Go template syntax with common variables:

- `{{.ProjectName}}` - The project name
- `{{.Namespace}}` - Kubernetes namespace
- `{{.ImageTag}}` - Container image tag
- `{{.Replicas}}` - Number of replicas
- Custom variables per template

### Security Features

All templates include:

- **Git Safety**: Automatic `.gitignore` generation
- **Secrets Management**: Separate credential files excluded from version control
- **YAML-Safe Passwords**: Generated passwords compatible with Kubernetes
- **Least Privilege**: Minimal required permissions
- **Secure Defaults**: Security-focused default configurations

## Available Templates

```mermaid
flowchart TB
    start["What are you building?"] --> q1{"Need a database?"}

    q1 -->|"No"| q2{"Dynamic content?"}
    q1 -->|"Yes"| q3{"PHP framework?"}

    q2 -->|"No"| static["✨ static<br/>HTML/CSS/JS sites"]
    q2 -->|"Yes (PHP)"| simplephp["✨ simplephp<br/>Simple PHP apps"]

    q3 -->|"Laravel"| laravel["✨ laravel<br/>Full framework"]
    q3 -->|"WordPress/None"| wordpress["✨ wordpress<br/>CMS & custom PHP"]
```

### Core Templates

#### Static Site - High-Performance Static Hosting
**Template ID**: `static`

A production-ready static site deployment with:
- Multi-stage Docker build (Python + Caddy)
- Persistent volume for content storage
- Rapid content synchronization for development
- Automatic HTTPS with cert-manager
- Built-in security headers and compression

[**Read Full Documentation →**](Static-Site-Template)

---

#### Simple PHP - Lightweight PHP Hosting
**Template ID**: `simplephp`

A lightweight PHP deployment without frameworks or databases:
- PHP-FPM + Nginx production setup
- No database requirement
- Content synchronization for development
- Automatic HTTPS with cert-manager
- Ideal for file repositories, landing pages, and legacy PHP

[**Read Full Documentation →**](SimplePHP-Template)

---

#### WordPress - Complete CMS Solution
**Template ID**: `wordpress`

A full-featured WordPress deployment with:
- WordPress application with persistent storage
- MariaDB database backend
- Ingress configuration for external access
- Secure credential management
- Security hardening

[**Read Full Documentation →**](WordPress-Template)

---

#### Laravel - PHP Application Framework
**Template ID**: `laravel`

A production-ready Laravel application deployment with:
- PHP-FPM + Nginx with supervisord
- MySQL database backend with persistent storage
- Multi-stage Docker build (Composer + Vite)
- Artisan command integration
- Queue workers and scheduler support
- Local development with docker-compose

[**Read Full Documentation →**](Laravel-Template)

## Using Templates

### Initialize Project with Template

```bash
# Create project directory
mkdir my-project && cd my-project

# Initialize with template
displace project init <template-name>

# Example: WordPress site
displace project init wordpress
```

### Template Listing and Information

```bash
# List all available templates
displace template list

# Show template details
displace template info wordpress
```

### Generated Project Structure

After initialization, you'll have:

```
my-project/
├── README.md             # Project documentation
├── .gitignore            # Git ignore rules
├── .credentials          # Credential file (git-ignored)
├── displace.yaml         # Project configuration
├── manifests/            # Kubernetes manifests
│   ├── 01-namespace.yaml
│   ├── 02-secrets.yaml
│   ├── 03-database.yaml
│   ├── 04-application.yaml
│   └── 05-ingress.yaml
└── secrets/              # Secret overrides (git-ignored)
    └── database-secret-override.yaml
```