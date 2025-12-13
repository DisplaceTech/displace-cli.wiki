# Displace CLI Roadmap

This page outlines planned features and improvements for the Displace CLI. Features are prioritized based on user feedback and development goals.

> **Note**: Roadmap items are subject to change based on community feedback and development priorities.

## Planned CLI Commands

The following commands are planned to provide a more integrated experience and reduce the need for direct `kubectl` usage.

### Priority 1: Core Operations (Daily Use)

| Planned Command | Description | Current Workaround |
|-----------------|-------------|-------------------|
| `displace project logs` | Stream logs from project pods | `kubectl logs` |
| `displace project shell` | Interactive shell access to pods | `kubectl exec -it` |
| `displace project port-forward` | Forward local port to service | `kubectl port-forward` |

**Expected Usage:**
```bash
# View logs with follow and tail
displace project logs --follow --tail=100

# Access application shell
displace project shell --component=app

# Forward port locally
displace project port-forward --port=8080
```

### Priority 2: Content & Data Operations

| Planned Command | Description | Current Workaround |
|-----------------|-------------|-------------------|
| `displace project sync` | Sync content to running pods | `kubectl cp` |
| `displace content backup` | Backup content from pods | `kubectl cp` |
| `displace project backup-db` | Backup database to local file | `kubectl exec -- mysqldump` |
| `displace project restore-db` | Restore database from backup | `kubectl exec -i -- mysql` |

**Expected Usage:**
```bash
# Sync local content to pods (static sites)
displace project sync ./content --watch

# Backup database
displace project backup-db --output=backup.sql

# Restore database
displace project restore-db --file=backup.sql
```

### Priority 3: Monitoring & Status

| Planned Command | Description | Current Workaround |
|-----------------|-------------|-------------------|
| `displace project events` | View Kubernetes events | `kubectl get events` |
| `displace project wait` | Wait for deployment ready | `kubectl wait` |

**Expected Usage:**
```bash
# View recent events
displace project events --tail=20

# Wait for deployment
displace project wait --timeout=120s
```

### Priority 4: Management Operations

| Planned Command | Description | Current Workaround |
|-----------------|-------------|-------------------|
| `displace project scale` | Scale deployment replicas | `kubectl scale` |
| `displace project validate` | Validate manifests | `kubectl apply --dry-run` |

**Expected Usage:**
```bash
# Scale to 5 replicas
displace project scale --replicas=5

# Validate manifests before deploy
displace project validate
```

---

## Provider Roadmap

### Available Now
- **AWS** (EKS) - Full support
- **Google Cloud Platform** (GKE) - Full support
- **DigitalOcean** (DOKS) - Full support

### In Development
- **Microsoft Azure** (AKS) - Expected Q1 2025

### Planned
- **Linode** (LKE)
- **Vultr** (VKE)
- **Hetzner** (hcloud)

---

## Template Roadmap

### Available Now
- **Static Site** - Production-ready static hosting
- **WordPress** - Complete CMS deployment
- **Laravel** - PHP application framework

### Planned Templates
- **Django** - Python web framework
- **Rails** - Ruby on Rails applications
- **Next.js** - React framework with SSR
- **NestJS** - Node.js framework
- **API Gateway** - Kong/Traefik configurations

---

## Infrastructure Features

### Planned Enhancements

| Feature | Description | Status |
|---------|-------------|--------|
| **Multi-cluster** | Manage deployments across clusters | Planned |
| **GitOps** | Automatic deployments from Git | Planned |
| **Secrets Management** | Integrated secrets handling | Planned |
| **Backup Automation** | Scheduled backups | Planned |
| **Cost Estimation** | Pre-deployment cost preview | Planned |

---

## Current Limitations

### Template Makefile Commands

Currently, template Makefiles use raw `kubectl` commands for some operations. These will be replaced with native `displace` commands as they become available:

| Operation | Current | Future |
|-----------|---------|--------|
| View logs | `kubectl logs` | `displace project logs` |
| Shell access | `kubectl exec` | `displace project shell` |
| Port forward | `kubectl port-forward` | `displace project port-forward` |
| Content sync | `kubectl cp` | `displace project sync` |
| Database backup | `kubectl exec -- mysqldump` | `displace project backup-db` |

### Workarounds

Until native commands are available, you can use the Makefile targets which wrap kubectl:

```bash
# View logs
make logs

# Access shell
make shell

# Port forward
make port-forward

# Sync content (static template)
make sync-content

# Database backup (WordPress/Laravel)
make backup-db
```

---

## Feature Requests

Have a feature request? We'd love to hear from you:

- **GitHub Issues**: [DisplaceTech/displace-cli/issues](https://github.com/DisplaceTech/displace-cli/issues)
- **Email**: [info@displace.tech](mailto:info@displace.tech)

When submitting a feature request, please include:
1. Use case description
2. Current workaround (if any)
3. Expected behavior

---

## Version History

See the [CLI Releases](https://github.com/DisplaceTech/displace-cli/releases) for detailed version history and changelogs.

### Recent Releases

| Version | Date | Highlights |
|---------|------|------------|
| 1.2.1 | Nov 2024 | Current stable release |

---

**Related Documentation:**
- [Quick Start Guide](Quick-Start) - Getting started
- [Troubleshooting](Troubleshooting) - Common issues
- [Cloud Providers](Cloud-Providers) - Provider documentation
