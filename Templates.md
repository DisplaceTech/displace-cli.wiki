# Application Templates

Application templates provide pre-built, production-ready deployment configurations for common use cases. These templates include all necessary Kubernetes manifests, configurations, and security settings to get your applications running quickly and safely.

## Overview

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
├── template.yaml           # Template metadata and variables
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

### Core Templates

#### WordPress - Complete CMS Solution
**Template ID**: `wordpress`

A full-featured WordPress deployment with:
- WordPress application with persistent storage
- MariaDB database backend
- Ingress configuration for external access
- Automated backup capabilities
- Security hardening

[**Read Full Documentation →**](WordPress-Template)

#### Static Site - Fast Static Content
**Template ID**: `static-site`

Optimized for static websites and SPAs:
- Nginx-based static content serving
- CDN-ready configuration
- SSL/TLS termination
- Gzip compression
- Cache headers optimization

#### API Service - REST API Backend
**Template ID**: `api`

Backend API service template:
- Configurable runtime (Node.js, Python, Go)
- Database connection support
- Health checks and readiness probes
- Horizontal Pod Autoscaling
- Load balancing configuration

#### Microservices - Service Mesh Ready
**Template ID**: `microservices`

Multi-service architecture:
- Service discovery configuration
- Inter-service communication
- Shared configuration management
- Distributed tracing setup
- Circuit breaker patterns

### Specialized Templates

> **Note**: Advanced templates may require a paid subscription for full functionality.

#### E-commerce - Online Store
**Template ID**: `ecommerce`

Complete e-commerce solution:
- Shopping cart and checkout
- Payment gateway integration
- Product catalog management
- Order processing workflow
- Analytics and reporting

#### Analytics Dashboard
**Template ID**: `analytics`

Data visualization platform:
- Time-series database (InfluxDB)
- Visualization tools (Grafana)
- Data ingestion pipelines
- Real-time dashboards
- Alert management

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

# Search templates by keyword
displace template search cms

# Show template versions
displace template versions wordpress
```

### Generated Project Structure

After initialization, you'll have:

```
my-project/
├── README.md              # Project documentation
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

## Template Development

### Creating Custom Templates

Create your own templates for internal use:

```bash
# Create template structure
mkdir my-template
cd my-template

# Create template metadata
cat > template.yaml << EOF
name: my-custom-app
version: 1.0.0
description: Custom application template
variables:
  - name: ProjectName
    description: Name of the project
  - name: DatabaseType
    description: Database type (mysql/postgres)
    default: mysql
EOF

# Create manifest templates
mkdir manifests
# ... add your .yaml.tmpl files
```

### Template Best Practices

1. **Use semantic versioning** for template versions
2. **Include comprehensive README** with setup instructions
3. **Provide sensible defaults** for all variables
4. **Follow Kubernetes best practices** in manifests
5. **Test templates thoroughly** before sharing
6. **Document security considerations** and required permissions

### Contributing Templates

Submit templates to the community:

1. Fork the [template repository](https://github.com/DisplaceTech/displace-templates)
2. Add your template following the structure guidelines
3. Include tests and documentation
4. Submit a pull request with detailed description

## Template Management

### Updating Templates

```bash
# Update template cache
displace template update

# Update specific template
displace template update wordpress

# Check for template updates
displace template check-updates
```

### Template Caching

Templates are cached locally for performance:

- **Cache Location**: `~/.displace/templates/`
- **Update Frequency**: Checked on each use, cached for 24 hours
- **Manual Refresh**: Use `displace template update`

### Private Templates

For private or enterprise templates:

```bash
# Configure private template repository
displace template repo add --name company-internal \
  --url https://templates.company.com

# Use private template
displace project init company-internal/custom-app
```

## Security Considerations

### Credential Management

Templates handle sensitive data securely:

1. **Separate Files**: Credentials stored in `.credentials` (git-ignored)
2. **Environment Variables**: Support for env-based configuration
3. **Secret Overrides**: Git-safe secret templating
4. **Validation**: Credential format validation during initialization

### Production Readiness

All templates include:

- **Resource Limits**: Prevent resource exhaustion
- **Health Checks**: Readiness and liveness probes
- **Security Context**: Non-root user execution
- **Network Policies**: Restrict pod communication
- **Pod Security Standards**: Enforce security baselines

### Secrets Best Practices

1. **Never commit secrets** to version control
2. **Use Kubernetes secrets** for sensitive configuration
3. **Rotate secrets regularly** using template support
4. **Audit secret access** with proper RBAC
5. **Use external secret management** for production

## Troubleshooting

### Common Template Issues

**Template not found:**
```bash
# Update template cache
displace template update

# List available templates
displace template list

# Check internet connectivity for remote templates
curl -I https://templates.displace.tech
```

**Initialization fails:**
```bash
# Check project directory is empty
ls -la

# Verify template syntax
displace template validate <template-name>

# Use verbose output for debugging
displace project init --verbose <template-name>
```

**Deployment issues:**
```bash
# Check generated manifests
kubectl apply --dry-run=client -f manifests/

# Validate Kubernetes syntax
kubeval manifests/*.yaml

# Check project configuration
displace project info
```

### Template Validation

```bash
# Validate template structure
displace template validate <template-name>

# Test template generation
displace template test <template-name> \
  --variable ProjectName=test \
  --variable DatabaseType=mysql

# Check template dependencies
displace template deps <template-name>
```

---

**Specialized Template Documentation:**
- [WordPress Template](WordPress-Template) - Complete WordPress deployment guide
- Custom Templates Guide - Creating and sharing templates
- Enterprise Templates - Private template repositories

**Related Documentation:**
- [Quick Start Guide](Quick-Start) - Getting started with templates
- [Local Providers](Local-Providers) - Local template testing
- [Cloud Providers](Cloud-Providers) - Production template deployments
