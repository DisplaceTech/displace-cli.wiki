# Displace CLI Documentation

Welcome to the Displace CLI – a powerful infrastructure management tool that simplifies Kubernetes deployments across any cloud provider or bare metal environment.

## What is Displace?

Displace is a modern CLI tool designed to **automate Kubernetes deployments and make infrastructure management simple**. Whether you're deploying to AWS, GCP, DigitalOcean, or running locally with k3d, Displace provides a unified experience with powerful features for modern infrastructure.

### Key Features

- **🌐 Multi-Cloud Support**: Deploy to AWS, GCP, DigitalOcean, or local k3d clusters with the same commands
- **🔧 Local Development**: Free local Kubernetes clusters for development and testing
- **📊 Robust Monitoring**: Built-in Prometheus, Grafana, and Alertmanager for complete observability
- **🔒 Security First**: Cloudflare Tunnel integration, secrets management, and security best practices
- **🚀 SRE Operations**: Rolling restarts, rollbacks, metrics, alerts, and runbooks built-in
- **⚡ Powerful CLI**: Accomplish complex tasks with simple, intuitive commands

## Core Commands

The Displace CLI is organized into several main command groups:

- **`displace auth`** - Authentication and API key management
- **`displace provider`** - Cloud provider configuration and management
- **`displace cluster`** - Kubernetes cluster lifecycle management
- **`displace project`** - Application project deployment and management
- **`displace registry`** - Container registry management
- **`displace config`** - CLI configuration management

## Quick Example

```bash
# Configure AWS provider
$ displace provider aws configure

# Create a Kubernetes cluster
$ displace cluster create production --provider aws

# Create your application from a template (i.e. WordPress)
$ displace project init wordpress

# Deploy your application
$ displace project deploy --cluster production

# Check cluster status
$ displace cluster status production --provider aws
```

## Getting Started

**New to Displace?** Follow our comprehensive **[Getting Started Guide](Getting-Started)** - a complete tutorial that takes you from zero to a running WordPress site in about 15 minutes.

### Free Local Development

Local development with Displace is **always free**. You can:

- Set up local Kubernetes clusters with [k3d](https://k3d.io/stable/)
- Deploy applications locally
- Test your configurations
- Learn the Displace workflow

For quick reference, see the [Quick Start Guide](Quick-Start).

### Paid Plans for Cloud Deployments

For deployments with cloud providers and advanced project templates, visit [displace.tech](https://displace.tech) to explore our paid plans that include:

- Multi-cloud provider integrations
- Advanced project templates
- Priority support
- Team collaboration features

## Documentation Structure

### Getting Started
- [Getting Started Guide](Getting-Started) - Complete tutorial: zero to WordPress in 15 minutes
- [Quick Start Guide](Quick-Start) - Installation and command reference

### Providers
- [Local Providers](Local-Providers) - Local development with k3d
- [Cloud Providers](Cloud-Providers) - AWS, GCP, Azure, and DigitalOcean
  - [DigitalOcean Setup Guide](DigitalOcean-Setup) - Simplest option for beginners
  - [AWS Setup Guide](AWS-Setup) - Step-by-step AWS configuration
  - [GCP Setup Guide](GCP-Setup) - Step-by-step Google Cloud configuration

### Application Templates
- [Templates Overview](Templates) - Pre-built application deployments
  - [Static Site Template](Static-Site-Template) - High-performance static hosting
  - [Simple PHP Template](SimplePHP-Template) - Lightweight PHP without frameworks
  - [WordPress Template](WordPress-Template) - Complete WordPress deployment
  - [Laravel Template](Laravel-Template) - PHP application framework

### Development Tools
- [Dev Mode](Dev-Mode) - Live file synchronization for rapid development
- [Container Registry](Container-Registry) - In-cluster image storage and management
- [Registry Commands](Registry) - CLI reference for registry operations

### Guides
- [Docker to Kubernetes](Docker-to-Kubernetes) - Migration guide for Docker Compose users
- [WordPress Customization](WordPress-Customization) - Themes, plugins, and hot-reload development

### Infrastructure & Security
- [Cloudflare Tunnel](Cloudflare-Tunnel) - Secure ingress without exposing infrastructure
- [Troubleshooting](Troubleshooting) - Common issues and solutions

### Reference
- [Changelog](Changelog) - Version history and release notes
- [Roadmap](Roadmap) - Planned features and CLI development

### Advanced Topics
- [Authentication](Authentication) - API keys, subscription tiers, and login
- [Monitoring](Monitoring) - Prometheus, Grafana, and Alertmanager
- [Configuration](Configuration) - Project and user configuration options
- [Security](Security) - Security best practices and hardening

## Community and Support

- **GitHub**: [DisplaceTech/displace-cli](https://github.com/DisplaceTech/displace-cli)
- **Issues**: Report bugs and request features on GitHub
- **Documentation**: This wiki contains comprehensive guides and references
- **Support**: Contact [support@displace.tech](mailto:support@displace.tech) for assistance

---

*Displace CLI - Infrastructure Management, Simplified*
