# Changelog

All notable changes to Displace are documented on this page. This changelog follows [Semantic Versioning](https://semver.org/) and is organized by release version.

## How to Read This Changelog

Each version entry includes:
- **Release Date** - When the version was released
- **Why Upgrade?** - Quick summary of the upgrade value
- **New Features** - Major additions with links to documentation
- **Improvements** - Enhancements to existing functionality
- **Bug Fixes** - Issues resolved in this release

---

## [v1.3.1](https://github.com/DisplaceTech/displace/releases/tag/v1.3.1)
**Released:** January 7, 2026

### Why Upgrade?
Patch release with CI/CD improvements. Upgrade if you're contributing to Displace or running the test suite in environments without Docker.

### Bug Fixes
- Fixed Go version compatibility in CI pipeline
- Made test coverage reporting more robust
- Skip registry integration tests when Docker/k3d is unavailable

---

## [v1.3.0](https://github.com/DisplaceTech/displace/releases/tag/v1.3.0)
**Released:** January 7, 2026

### Why Upgrade?
**Major release** with comprehensive SRE (Site Reliability Engineering) features. This release transforms Displace from a deployment tool into a complete operations platform. Upgrade if you need production-grade observability, disaster recovery, or operational automation.

### New Features

#### SRE Operations
| Feature | Command | Documentation |
|---------|---------|---------------|
| **Live Status Monitoring** | `displace project status --watch` | [Quick Start](Quick-Start#project-status) |
| **Rolling Restarts** | `displace project restart` | [Quick Start](Quick-Start#project-restart) |
| **Deployment Rollback** | `displace project rollback` | [Quick Start](Quick-Start#project-rollback) |
| **Deployment History** | `displace project history` | [Quick Start](Quick-Start#project-history) |
| **Manifest Backup** | `displace project backup` | [Quick Start](Quick-Start#project-backup) |
| **Resource Metrics** | `displace project metrics` | [Quick Start](Quick-Start#project-metrics) |
| **Alerting Setup** | `displace project alerts` | [Quick Start](Quick-Start#project-alerts) |
| **Troubleshooting Runbooks** | `displace project runbook` | [Quick Start](Quick-Start#project-runbook) |
| **Dry-Run Destroy** | `displace project destroy --dry-run` | [Quick Start](Quick-Start#project-destroy) |

#### Cluster Management
| Feature | Command | Documentation |
|---------|---------|---------------|
| **Node Scaling** | `displace cluster scale` | [Quick Start](Quick-Start#cluster-scale) |

#### Templates
| Feature | Description | Documentation |
|---------|-------------|---------------|
| **Laravel Template** | Full PHP framework deployment | [Laravel Template](Laravel-Template) |
| **Simple PHP Template** | Lightweight PHP hosting | [SimplePHP Template](SimplePHP-Template) |

#### Developer Experience
| Feature | Command | Documentation |
|---------|---------|---------------|
| **Auto-Build Deploy** | `displace project deploy --build` | [Quick Start](Quick-Start#project-deploy) |
| **Development Mode** | `displace project dev` | [Dev Mode](Dev-Mode) |
| **Container Registry** | `displace registry` commands | [Registry](Registry) |

### Improvements
- Auto-merge kubeconfig after cloud cluster creation
- Bumped default Kubernetes version to 1.32 for AWS
- Added comprehensive registry integration tests
- Registry detection added to upgrade routine

### Bug Fixes
- Fixed k3d agent node detection for cluster scaling
- Fixed template path handling in dev mode bypass
- Fixed GKE cluster deletion process
- Fixed stale kubeconfig entries on cluster destroy
- Fixed GCP zonal cluster to avoid regional SSD quota issues
- Reduced GKE disk size to fit within quota limits
- Fixed AWS provider credentials loading

---

## [v1.2.2](https://github.com/DisplaceTech/displace/releases/tag/v1.2.2)
**Released:** November 22, 2025

### Why Upgrade?
Patch release fixing Cloudflared DaemonSet issues. Upgrade if you use Cloudflare Tunnel integration and experience pod scheduling problems.

### Bug Fixes
- Fixed Cloudflared DaemonSet configuration for proper pod distribution

---

## [v1.2.1](https://github.com/DisplaceTech/displace/releases/tag/v1.2.1)
**Released:** November 22, 2025

### Why Upgrade?
Patch release fixing Cloudflared installation. Upgrade if Cloudflare Tunnel setup fails during cluster bootstrap.

### Bug Fixes
- Fixed Cloudflared installation process during cluster setup

---

## [v1.2.0](https://github.com/DisplaceTech/displace/releases/tag/v1.2.0)
**Released:** November 22, 2025

### Why Upgrade?
Adds Cloudflare Tunnel support for secure, zero-trust access to your clusters without exposing public IPs. Upgrade if you want secure remote access or need to expose services behind NAT/firewalls.

### New Features

| Feature | Command | Documentation |
|---------|---------|---------------|
| **Cloudflare Tunnel** | `displace tunnel` commands | [Cloudflare Tunnel](Cloudflare-Tunnel) |
| **Authentication** | `displace auth login` | [Authentication](Authentication) |

### Improvements
- Improved install/update experience
- Better handling of imported clusters
- Configuration setup improvements

---

## [v1.1.0](https://github.com/DisplaceTech/displace/releases/tag/v1.1.0)
**Released:** October 22, 2025

### Why Upgrade?
Significant cluster management enhancements. Upgrade for improved multi-cluster workflows and better operational control.

### New Features

| Feature | Description | Documentation |
|---------|-------------|---------------|
| **Cluster Management** | Enhanced cluster operations | [Quick Start](Quick-Start#cluster-commands) |
| **Multi-Cluster Support** | Better handling of multiple clusters | [Cloud Providers](Cloud-Providers) |

### Improvements
- Cluster management enhancements for reliability
- Improved cluster lifecycle operations

---

## [v1.0.3](https://github.com/DisplaceTech/displace/releases/tag/v1.0.3)
**Released:** September 2, 2025

### Why Upgrade?
Bug fixes for macOS and static site template. Upgrade if you're on macOS or deploying static sites.

### Bug Fixes
- Fixed macOS build and installation paths
- Fixed static site templating issues
- Fixed storage class configuration

---

## [v1.0.2](https://github.com/DisplaceTech/displace/releases/tag/v1.0.2)
**Released:** August 24, 2025

### Why Upgrade?
Documentation and version display improvements.

### Improvements
- Added version instructions
- Improved version display

---

## [v1.0.1](https://github.com/DisplaceTech/displace/releases/tag/v1.0.1)
**Released:** August 24, 2025

### Why Upgrade?
AWS provider improvements. Upgrade if you're deploying to AWS EKS.

### Improvements
- AWS provider revisions for better EKS support
- Improved IAM policy handling
- Better node group management

### Bug Fixes
- Fixed IAM policy configuration
- Fixed Kubernetes node group issues

---

## [v1.0.0](https://github.com/DisplaceTech/displace/releases/tag/v1.0.0)
**Released:** August 23, 2025

### Why Upgrade?
**First stable release!** This is the initial production-ready version of Displace with core functionality for local and AWS deployments.

### New Features

#### Core Platform
| Feature | Description | Documentation |
|---------|-------------|---------------|
| **Local Provider** | k3d-based local Kubernetes clusters | [Local Providers](Local-Providers) |
| **AWS Provider** | EKS cluster provisioning | [AWS Setup](AWS-Setup) |
| **WordPress Template** | Production-ready WordPress deployment | [WordPress Template](WordPress-Template) |
| **Static Site Template** | High-performance static hosting | [Static Site Template](Static-Site-Template) |

#### Project Management
| Feature | Command | Documentation |
|---------|---------|---------------|
| **Project Init** | `displace project init` | [Getting Started](Getting-Started) |
| **Project Deploy** | `displace project deploy` | [Quick Start](Quick-Start#project-deploy) |
| **Project Status** | `displace project status` | [Quick Start](Quick-Start#project-status) |
| **Project Destroy** | `displace project destroy` | [Quick Start](Quick-Start#project-destroy) |

#### Cluster Operations
| Feature | Command | Documentation |
|---------|---------|---------------|
| **Cluster Create** | `displace cluster create` | [Quick Start](Quick-Start#cluster-create) |
| **Cluster List** | `displace cluster list` | [Quick Start](Quick-Start#cluster-list) |
| **Cluster Status** | `displace cluster status` | [Quick Start](Quick-Start#cluster-status) |
| **Cluster Destroy** | `displace cluster destroy` | [Quick Start](Quick-Start#cluster-destroy) |
| **Cluster Bootstrap** | `displace cluster bootstrap` | [Quick Start](Quick-Start#cluster-bootstrap) |

#### Monitoring
| Feature | Description | Documentation |
|---------|-------------|---------------|
| **Prometheus** | Metrics collection | [Monitoring](Monitoring) |
| **Grafana** | Visualization dashboards | [Monitoring](Monitoring) |
| **Alertmanager** | Alert routing | [Monitoring](Monitoring) |

#### Platform Features
| Feature | Description | Documentation |
|---------|-------------|---------------|
| **API Authentication** | JWT-based auth | [Authentication](Authentication) |
| **Entitlements** | License management | - |
| **Auto-Update** | Self-updating CLI | [Quick Start](Quick-Start#upgrade) |

---

## [v0.1.0](https://github.com/DisplaceTech/displace/releases/tag/v0.1.0)
**Released:** April 3, 2025

### Why Upgrade?
Initial alpha release. Not recommended for production use.

### Features
- Initial project scaffolding
- Basic cluster management
- Early template support

---

## Upgrade Guide

### Checking Your Version

```bash
displace version
```

### Upgrading Displace

```bash
# Upgrade to latest version
displace upgrade

# Or reinstall
curl -sSL https://get.displace.sh | bash
```

### Version Compatibility

| Version | Kubernetes | Docker | Notes |
|---------|------------|--------|-------|
| v1.3.x | 1.28-1.32 | 20.10+ | Current stable |
| v1.2.x | 1.28-1.31 | 20.10+ | Cloudflare Tunnel support |
| v1.1.x | 1.28-1.30 | 20.10+ | Enhanced cluster management |
| v1.0.x | 1.28-1.29 | 20.10+ | Initial stable release |

---

## Release Schedule

Displace follows semantic versioning:
- **Major versions** (x.0.0): Breaking changes, major new capabilities
- **Minor versions** (0.x.0): New features, backwards compatible
- **Patch versions** (0.0.x): Bug fixes, security updates

Releases are published as needed, with patch releases for critical fixes and minor releases for new features.

---

**Related Documentation:**
- [Getting Started](Getting-Started) - New to Displace? Start here
- [Quick Start](Quick-Start) - Command reference
- [CLI Roadmap](CLI-Roadmap) - Upcoming features
