# Static Site Template

The Static Site template provides a production-ready deployment for modern static websites on Kubernetes. Built with performance and developer experience in mind, it features rapid content synchronization for development and robust container-based deployment for production.

> **Template Repository**: [github.com/DisplaceTech/displace-template-static](https://github.com/DisplaceTech/displace-template-static)

## Overview

The Static Site template includes:

- **Multi-Stage Docker Build**: Python with uv for building, Caddy for serving
- **Kubernetes Manifests**: Production-ready deployment without Helm complexity
- **Content Synchronization**: Update content without rebuilding containers (development)
- **Automatic HTTPS**: SSL certificates via cert-manager and Let's Encrypt
- **Cross-Platform Tooling**: Makefile that works on Linux, macOS, and Windows
- **Built-in Monitoring**: Health checks, resource limits, and observability
- **Security First**: Non-root containers, security contexts, and best practices

## Quick Start

```bash
# Create project directory
mkdir my-static-site && cd my-static-site

# Initialize static site project
displace project init static

# You'll be prompted for:
# - Project name (e.g., "my-blog")
# - Kubernetes namespace (defaults to project name)
# - Domain name (e.g., "blog.example.com")

# Deploy to local cluster
displace project deploy --cluster displace-local

# Get access information
displace project info
```

## Template Structure

After initialization, you'll have:

```
my-static-site/
├── README.md                         # Generated project documentation
├── .gitignore                        # Git ignore file (protects secrets)
├── .credentials                      # Credential file (git-ignored)
├── Dockerfile                        # Multi-stage build definition
├── Makefile                          # Cross-platform commands
├── pyproject.toml                    # Python project configuration
├── content/                          # Your static site content
│   ├── index.html                    # Homepage
│   └── assets/                       # CSS, JS, images
│       ├── style.css
│       └── favicon.svg
├── src/                              # Build scripts (optional)
│   └── build.py                      # Custom build logic
└── manifests/                        # Kubernetes manifests
    ├── 01-namespace.yaml             # Namespace definition
    ├── 02-content-pvc.yaml           # Persistent Volume Claim
    ├── 03-caddy-config.yaml          # Caddy web server config
    ├── 04-deployment.yaml            # Multi-container deployment
    ├── 05-service.yaml               # Service definition
    └── 06-ingress.yaml               # Ingress with SSL
```

## Template Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `{{.ProjectName}}` | Project name | Required |
| `{{.Namespace}}` | Kubernetes namespace | Same as project name |
| `{{.Domain}}` | Domain for the static site | Required |
| `{{.ImageTag}}` | Docker image tag | `latest` |
| `{{.Replicas}}` | Number of pod replicas | `2` |
| `{{.StorageClass}}` | Kubernetes storage class | `standard` |
| `{{.StorageSize}}` | Content storage PVC size | `1Gi` |
| `{{.IngressClass}}` | Ingress controller class | `nginx` |
| `{{.CertIssuer}}` | Cert-manager cluster issuer | `letsencrypt-prod` |
| `{{.MemoryLimit}}` | Container memory limit | `128Mi` |
| `{{.CPULimit}}` | Container CPU limit | `100m` |

## Architecture

### Multi-Stage Docker Build

1. **Build Stage**: Uses `ghcr.io/astral-sh/uv:debian` to install Python dependencies and run build scripts
2. **Runtime Stage**: Uses `caddy:alpine` for high-performance serving with automatic HTTPS

### Kubernetes Deployment

- **Init Container**: Copies initial content from image to PVC
- **Main Container**: Caddy server serving content from PVC
- **Persistent Storage**: PVC for content that persists across deployments
- **ConfigMap**: Caddy configuration with security headers and optimizations

## Content Management

### Development: Content Sync

Update content without rebuilding containers - ideal for rapid iteration:

```bash
# Edit your content locally
vim content/index.html
vim content/assets/style.css

# Sync to all running pods instantly (no rebuild/restart)
make sync-content

# View changes immediately in browser
```

> **Important**: Content sync is designed for **development environments only**. For production, always use the full rebuild approach.

### Production: Full Rebuild

For production deployments, use the complete build and deploy workflow:

```bash
# Build and deploy everything
make deploy

# Or separate steps:
make build    # Build Docker image
make push     # Push to registry
make apply    # Apply Kubernetes manifests
```

## Available Commands

The generated Makefile includes comprehensive commands:

### Development
| Command | Description |
|---------|-------------|
| `make dev` | Start local development server |
| `make build` | Build Docker image locally |
| `make sync-content` | Sync content to running pods |

### Deployment
| Command | Description |
|---------|-------------|
| `make deploy` | Deploy using Displace CLI (recommended) |
| `make apply` | Apply Kubernetes manifests directly |
| `make destroy` | Remove deployment from cluster |

### Monitoring
| Command | Description |
|---------|-------------|
| `make status` | Check deployment status |
| `make logs` | View application logs |
| `make events` | View recent cluster events |

### Access
| Command | Description |
|---------|-------------|
| `make shell` | Access running pod shell |
| `make port-forward` | Forward local port to service |
| `make open` | Open site in browser |

### Utilities
| Command | Description |
|---------|-------------|
| `make validate` | Validate Kubernetes manifests |
| `make backup-content` | Backup content from pod |
| `make info` | Display project information |

## Deployment

### Local Development

```bash
# Deploy to local k3d cluster
displace project deploy --cluster displace-local

# Access your site
# Automatic: http://my-static-site.local.displace.tech
# Or via port forward:
make port-forward
# Then visit http://localhost:8080
```

### Production Deployment

```bash
# Create production cluster
displace cluster create production --provider aws

# Deploy to production
displace project deploy --cluster production

# Configure DNS to point to cluster ingress
# Access via your configured domain with automatic HTTPS
```

## Customization

### Custom Build Process

Modify `src/build.py` to add custom build logic:

```python
# Example: Process Markdown files
import markdown

def build_markdown():
    # Convert .md files to .html
    for md_file in Path('content').glob('**/*.md'):
        html_content = markdown.markdown(md_file.read_text())
        output_file = md_file.with_suffix('.html')
        output_file.write_text(html_content)
```

### Content Structure

Organize content for maintainability:

```
content/
├── index.html
├── about/
│   └── index.html
├── blog/
│   ├── index.html
│   └── posts/
│       └── my-first-post.html
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
└── api/
    └── data.json
```

### Resource Allocation

Edit `manifests/04-deployment.yaml` to adjust resources:

```yaml
resources:
  requests:
    memory: "128Mi"  # Increase for larger sites
    cpu: "100m"
  limits:
    memory: "256Mi"
    cpu: "200m"
```

### Scaling

Increase replicas for higher availability:

```yaml
# In manifests/04-deployment.yaml
replicas: 3  # Default is 2
```

## Security Features

### Git Safety
- Automatic `.gitignore` generation protects sensitive files
- Separate credential files (`.credentials`) excluded from version control

### Container Security
- Non-root containers with explicit user creation
- Resource limits and security contexts
- Read-only root filesystems where possible
- Health checks and liveness probes

### Network Security
- Automatic HTTPS with cert-manager integration
- Security headers (HSTS, XSS protection, etc.)
- Ingress-level SSL termination
- Internal cluster communication only

## Troubleshooting

### Pods Not Starting

```bash
# Check pod status
make status

# View detailed pod information
kubectl describe pods -n [namespace] -l app=[project-name]

# Check events
make events
```

**Common causes:**
- Image pull failures
- Resource constraints
- PVC mounting issues

### Content Sync Failing

```bash
# Verify pods are running
make status

# Check if PVC is mounted
kubectl exec -n [namespace] deployment/[project-name] -c caddy -- ls -la /srv

# Manual sync to single pod
POD=$(kubectl get pod -n [namespace] -l app=[project-name] -o jsonpath='{.items[0].metadata.name}')
kubectl cp content/. [namespace]/$POD:/srv/ -c caddy
```

### HTTPS Certificate Issues

```bash
# Check certificate status
kubectl get certificates -n [namespace]

# Check cert-manager logs
kubectl logs -n cert-manager deployment/cert-manager

# Check ingress configuration
kubectl describe ingress -n [namespace] [project-name]
```

### Site Not Accessible

```bash
# Check service endpoints
kubectl get endpoints -n [namespace] [project-name]

# Test internal connectivity
make port-forward
# Then visit http://localhost:8080

# Check ingress controller logs
kubectl logs -n ingress-nginx deployment/ingress-nginx-controller
```

## Requirements

- **Kubernetes**: 1.20+
- **Docker**: 20.10+
- **kubectl**: For cluster access
- **Optional**: uv, python3 for custom builds

---

**Related Documentation:**
- [Application Templates](Templates) - Overview of all templates
- [Quick Start Guide](Quick-Start) - Getting started with Displace
- [Local Providers](Local-Providers) - Local static site development
- [Cloud Providers](Cloud-Providers) - Production static site hosting
