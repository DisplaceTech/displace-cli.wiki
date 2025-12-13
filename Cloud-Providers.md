# Cloud Providers

Cloud providers enable you to deploy and manage Kubernetes clusters in production environments across multiple cloud platforms. Displace abstracts the complexity of each cloud provider while giving you the flexibility to leverage their unique features.

> **Note**: Cloud provider features require a paid plan. Visit [displace.tech](https://displace.tech) for subscription options. Local development is always free.

## Setup Guides

New to cloud providers? Start with our beginner-friendly setup guides:

| Provider | Guide | Status | Complexity |
|----------|-------|--------|------------|
| **DigitalOcean** | [DigitalOcean Setup Guide](DigitalOcean-Setup) | ✅ Available | ⭐ Easiest |
| **AWS** | [AWS Setup Guide](AWS-Setup) | ✅ Available | ⭐⭐⭐ Complex |
| **GCP** | [GCP Setup Guide](GCP-Setup) | ✅ Available | ⭐⭐ Medium |
| **Azure** | Coming Soon | 🚧 In Development | - |

> **New to cloud?** Start with [DigitalOcean](DigitalOcean-Setup) - it's the simplest provider with just one API token needed.

These guides assume zero cloud experience and walk you through every step.

## Overview

Displace supports multiple cloud providers with a unified interface:

- **DigitalOcean** - DigitalOcean Kubernetes (DOKS) ✅ **Available** ⭐ Simplest
- **AWS** - Amazon Elastic Kubernetes Service (EKS) ✅ **Available**
- **Google Cloud Platform** - Google Kubernetes Engine (GKE) ✅ **Available**
- **Microsoft Azure** - Azure Kubernetes Service (AKS) 🚧 **Coming Soon**

Each provider offers:
- Managed Kubernetes clusters
- Integrated monitoring and logging
- Cloudflare Tunnel for secure ingress
- Auto-scaling capabilities
- Security best practices
- Load balancing and ingress
- Persistent storage solutions

## AWS Provider ✅

Amazon Web Services (AWS) integration provides production-ready EKS clusters with full AWS ecosystem integration.

> **First time?** See our [Complete AWS Setup Guide](AWS-Setup) for step-by-step instructions.

### Prerequisites

- **AWS Account**: Active AWS account with appropriate permissions
- **AWS CLI**: Configured with access keys or IAM roles
- **IAM Permissions**: Required permissions for EKS, VPC, EC2, and related services
- **Displace Subscription**: Required for AWS provider features

### AWS IAM Permissions

Your AWS credentials need the following permissions. Create a custom IAM policy with this JSON and attach it to your IAM user:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "eks:ListClusters",
        "eks:DescribeCluster",
        "eks:CreateCluster",
        "eks:DeleteCluster",
        "eks:UpdateClusterConfig",
        "eks:UpdateClusterVersion",
        "eks:ListNodegroups",
        "eks:CreateNodegroup",
        "eks:DeleteNodegroup",
        "eks:UpdateNodegroupConfig",
        "eks:DescribeNodegroup",
        "eks:ListUpdates",
        "eks:DescribeUpdate",
        "eks:ListFargateProfiles",
        "eks:CreateFargateProfile",
        "eks:DeleteFargateProfile",
        "eks:DescribeFargateProfile",
        "eks:TagResource",
        "eks:UntagResource",
        "eks:ListTagsForResource"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "iam:PassRole"
      ],
      "Resource": [
        "arn:aws:iam::*:role/eks-*",
        "arn:aws:iam::*:role/AmazonEKS*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "iam:CreateServiceLinkedRole"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "iam:AWSServiceName": [
            "eks.amazonaws.com",
            "eks-nodegroup.amazonaws.com"
          ]
        }
      }
    },
    {
      "Effect": "Allow",
      "Action": [
        "iam:GetRole"
      ],
      "Resource": "arn:aws:iam::*:role/aws-service-role/eks-nodegroup.amazonaws.com/AWSServiceRoleForAmazonEKSNodegroup"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeVpcs",
        "ec2:DescribeSubnets",
        "ec2:DescribeSecurityGroups",
        "ec2:DescribeRouteTables",
        "ec2:DescribeInternetGateways",
        "ec2:DescribeNatGateways",
        "ec2:DescribeVpcEndpoints",
        "ec2:DescribeAvailabilityZones"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ec2:CreateVpc",
        "ec2:CreateSubnet",
        "ec2:CreateSecurityGroup",
        "ec2:CreateRouteTable",
        "ec2:CreateInternetGateway",
        "ec2:CreateNatGateway",
        "ec2:CreateVpcEndpoint",
        "ec2:CreateTags",
        "ec2:ModifyVpcAttribute",
        "ec2:ModifySubnetAttribute",
        "ec2:AuthorizeSecurityGroupIngress",
        "ec2:AuthorizeSecurityGroupEgress",
        "ec2:RevokeSecurityGroupIngress",
        "ec2:RevokeSecurityGroupEgress",
        "ec2:CreateRoute",
        "ec2:DeleteRoute",
        "ec2:ReplaceRoute",
        "ec2:AssociateRouteTable",
        "ec2:DisassociateRouteTable",
        "ec2:AttachInternetGateway",
        "ec2:DetachInternetGateway"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DeleteVpc",
        "ec2:DeleteSubnet",
        "ec2:DeleteSecurityGroup",
        "ec2:DeleteRouteTable",
        "ec2:DeleteInternetGateway",
        "ec2:DeleteNatGateway"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ec2:CreateLaunchTemplate",
        "ec2:CreateLaunchTemplateVersion",
        "ec2:DescribeLaunchTemplates",
        "ec2:DescribeLaunchTemplateVersions",
        "ec2:DeleteLaunchTemplate",
        "ec2:DeleteLaunchTemplateVersions"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ec2:RunInstances",
        "ec2:DescribeInstances",
        "ec2:TerminateInstances",
        "ec2:StartInstances",
        "ec2:StopInstances"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ec2:CreateKeyPair",
        "ec2:DescribeKeyPairs",
        "ec2:DeleteKeyPair"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ec2:AllocateAddress",
        "ec2:DescribeAddresses",
        "ec2:ReleaseAddress"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "autoscaling:CreateAutoScalingGroup",
        "autoscaling:DescribeAutoScalingGroups",
        "autoscaling:UpdateAutoScalingGroup",
        "autoscaling:DeleteAutoScalingGroup",
        "autoscaling:CreateLaunchConfiguration",
        "autoscaling:DescribeLaunchConfigurations",
        "autoscaling:DeleteLaunchConfiguration"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "iam:CreateRole",
        "iam:DeleteRole",
        "iam:GetRole",
        "iam:ListAttachedRolePolicies",
        "iam:ListRolePolicies",
        "iam:PutRolePolicy",
        "iam:DeleteRolePolicy",
        "iam:AttachRolePolicy",
        "iam:DetachRolePolicy",
        "iam:PassRole"
      ],
      "Resource": [
        "arn:aws:iam::*:role/eks-*",
        "arn:aws:iam::*:role/AmazonEKSClusterRole",
        "arn:aws:iam::*:role/AmazonEKSNodeRole"
      ]
    }
  ]
}
```

**Alternative**: You can attach the AWS managed policy `AmazonEKSFullAccess` for broader permissions (note: this provides more access than the custom policy above).

> **Tip**: You can always get the latest AWS policy requirements by running `displace provider aws policy` after logging in to your Displace account.

### Setup AWS Provider

1. **Configure AWS Provider**
   ```bash
   displace provider aws configure
   ```

2. **Follow Interactive Setup**
   The command will prompt you for:
   - AWS Region (default: us-east-1)
   - AWS profile to use (default: default)
   - The command uses your existing AWS CLI configuration

3. **Test Provider Configuration**
   ```bash
   displace provider test aws
   ```

### Create AWS Cluster

```bash
# Create production EKS cluster
displace cluster create production \
  --provider aws-prod \
  --node-count 3 \
  --node-type m5.large \
  --region us-west-2

# List clusters
displace cluster list

# Check cluster status
displace cluster status production
```

### AWS Cluster Features

**Managed Control Plane**
- Fully managed Kubernetes control plane
- Multi-AZ deployment for high availability
- Automatic security patching and updates

**Worker Nodes**
- EC2 instances with Auto Scaling Groups
- Managed node groups with automatic AMI updates
- Spot instance support for cost optimization

**Networking**
- VPC with public and private subnets
- Application Load Balancer integration
- Security groups with least-privilege access

**Storage**
- EBS CSI driver for persistent volumes
- Multiple storage classes (gp3, io1, etc.)
- Automatic volume encryption

**Security**
- IAM roles for service accounts (IRSA)
- AWS security groups and NACLs
- Pod Security Standards enforcement

### AWS Configuration Options

```bash
# Custom VPC and subnets
displace cluster create production \
  --provider aws-prod \
  --vpc-id vpc-12345678 \
  --subnet-ids subnet-12345,subnet-67890

# Spot instances for cost savings
displace cluster create staging \
  --provider aws-prod \
  --node-type m5.large \
  --spot-instances \
  --max-spot-price 0.10

# Custom Kubernetes version
displace cluster create production \
  --provider aws-prod \
  --k8s-version 1.28
```

### AWS Monitoring Integration

Displace automatically configures:

**Built-in Stack:**
- **Prometheus**: Metrics collection and storage
- **Grafana**: Visualization dashboards
- **Alertmanager**: Alert routing and notification
- **Cloudflare Tunnel**: Secure ingress (see [Cloudflare Tunnel](Cloudflare-Tunnel) guide)

**AWS-Specific Integrations:**
- **CloudWatch Container Insights**: Pod and cluster metrics
- **AWS Load Balancer Controller**: ALB/NLB integration
- **EBS CSI Driver**: Persistent volume management
- **Cluster Autoscaler**: Automatic node scaling

### AWS Cost Optimization

**Right-sizing Recommendations:**
```bash
# Check cluster resource usage (requires kubectl access)
kubectl top nodes
kubectl top pods --all-namespaces

# Monitor cluster utilization over time
kubectl get hpa --all-namespaces
```

**Spot Instance Usage:**
- Use spot instances for development/testing
- Mix spot and on-demand for production resilience
- Configure appropriate interruption handling

## Google Cloud Platform ✅

Google Cloud Platform (GCP) integration provides production-ready GKE clusters with full Google Cloud ecosystem integration.

> **First time?** See our [Complete GCP Setup Guide](GCP-Setup) for step-by-step instructions.

### Prerequisites

- **GCP Account**: Google Cloud account with billing enabled
- **Service Account**: Service account with appropriate IAM roles
- **Service Account Key**: JSON key file for authentication
- **Displace Subscription**: Required for GCP provider features

### GCP IAM Roles

Your service account needs these IAM roles:

| Role | Purpose |
|------|---------|
| `roles/container.admin` | GKE cluster management |
| `roles/compute.admin` | Compute resources (nodes, VPCs, firewalls) |
| `roles/iam.serviceAccountUser` | Using service accounts for node pools |
| `roles/serviceusage.serviceUsageAdmin` | Enable required APIs |

### Required APIs

Enable these APIs in your GCP project:

- Kubernetes Engine API (`container.googleapis.com`)
- Compute Engine API (`compute.googleapis.com`)
- Cloud Resource Manager API (`cloudresourcemanager.googleapis.com`)

### Quick Start

```bash
# Configure GCP provider
displace provider gcp configure
# Prompts for: service account key path, project ID, region

# Test configuration
displace provider test gcp

# Create a cluster
displace cluster create my-cluster --provider gcp
```

### GKE Cluster Features

- **Standard Mode**: Full control over node configuration
- **Autoscaling**: Automatic node scaling (1-10 nodes default)
- **Node Types**: e2-medium by default (cost-effective)
- **Networking**: VPC-native clusters with secondary ranges
- **Security**: Workload Identity ready

### Cost Considerations

| Resource | Approximate Cost |
|----------|------------------|
| GKE management fee | Free (one zonal cluster) |
| e2-medium node | ~$25/month |
| e2-small node | ~$15/month |
| Regional cluster | +$0.10/hour management |

> **Tip**: New GCP accounts receive $300 in free credits for 90 days

## Microsoft Azure 🚧

> **Status**: Coming Soon
>
> Azure Kubernetes Service (AKS) support is in development. Expected features:

**Planned Features:**
- AKS cluster provisioning
- Azure Active Directory integration
- Azure Load Balancer integration
- Azure Disk and File CSI drivers
- Azure Monitor for containers
- Pod Identity and RBAC integration

**Estimated Availability**: Q3 2025

To express interest or get updates on Azure support:
- Contact us at [info@displace.tech](mailto:info@displace.tech)
- Follow our [GitHub repository](https://github.com/DisplaceTech/displace-cli) for updates

## DigitalOcean ✅ (Recommended for Beginners)

DigitalOcean is the **simplest cloud provider** to get started with. Just one API token - no complex IAM policies or service accounts required.

> **First time with cloud?** [Start with our DigitalOcean Setup Guide](DigitalOcean-Setup) - you'll be running in 5 minutes.

### Why DigitalOcean?

| Feature | DigitalOcean | AWS | GCP |
|---------|--------------|-----|-----|
| Setup complexity | 1 API token | IAM user + policy | Service account + roles |
| Control plane cost | **Free** | $72/month | Free |
| Minimum node | $12/month | ~$50/month | ~$25/month |
| Setup time | ~5 minutes | ~20 minutes | ~15 minutes |

### Prerequisites

- **DigitalOcean Account**: Free to create at [digitalocean.com](https://digitalocean.com)
- **API Token**: One token with Full Access scope
- **Displace Subscription**: Required for DigitalOcean provider features

### Quick Start

```bash
# Configure DigitalOcean provider (just needs one API token!)
displace provider digitalocean configure
# Or use the short alias:
displace provider do configure

# Test configuration
displace provider test do

# Create a cluster
displace cluster create my-cluster --provider do
```

### DOKS Cluster Features

- **Free Control Plane**: Only pay for worker nodes
- **Autoscaling**: Automatic node scaling (1-3 nodes default)
- **Managed Upgrades**: Kubernetes version updates handled by DO
- **Load Balancers**: Easy integration ($12/month each)
- **Block Storage**: Persistent volumes via CSI driver

### Node Pricing

| Node Size | vCPUs | RAM | Monthly Cost |
|-----------|-------|-----|--------------|
| `s-1vcpu-2gb` | 1 | 2GB | $12 |
| `s-2vcpu-4gb` | 2 | 4GB | $24 |
| `s-4vcpu-8gb` | 4 | 8GB | $48 |

### Available Regions

| Region | Location |
|--------|----------|
| `nyc3` | New York |
| `sfo3` | San Francisco |
| `lon1` | London |
| `ams3` | Amsterdam |
| `sgp1` | Singapore |

> **Full Guide**: [DigitalOcean Setup Guide](DigitalOcean-Setup)

## Provider Management

### General Commands

These commands work with all cloud providers:

```bash
# List all configured providers
displace provider list

# Test provider connectivity
displace provider test <provider-type>

# Configure AWS provider
displace provider aws configure
displace provider aws audit    # Check AWS configuration
displace provider aws edit     # Edit AWS configuration
displace provider aws policy   # Show required IAM policy
```

### Authentication and Subscription Management

```bash
# Login to Displace for provider access
displace auth login

# Check subscription status and tier
displace auth status
```

## Multi-Cloud Deployments

Deploy the same application across multiple cloud providers:

```bash
# Deploy to AWS
displace project deploy --cluster aws-production

# Deploy to GCP (when available)
displace project deploy --cluster gcp-production

# Deploy to Azure (when available)  
displace project deploy --cluster azure-production
```

## Best Practices

### Security

1. **Use IAM roles and service accounts** instead of API keys when possible
2. **Enable cluster logging and monitoring** for all clusters
3. **Implement network policies** to restrict pod communication
4. **Regular security updates** for nodes and cluster components
5. **Use secrets management** for sensitive configuration data

### High Availability

1. **Multi-AZ deployments** for production workloads
2. **Cluster autoscaling** for handling traffic spikes
3. **Pod disruption budgets** for graceful updates
4. **Health checks** and readiness probes for all applications
5. **Backup strategies** for persistent data

### Cost Management

1. **Right-size resources** based on actual usage
2. **Use spot instances** for non-critical workloads  
3. **Implement cluster autoscaling** to match demand
4. **Regular cleanup** of unused resources
5. **Monitor costs** and set up billing alerts

### Operations

1. **Infrastructure as Code** - All cluster configs are versioned
2. **Blue-green deployments** for zero-downtime updates
3. **Centralized logging** across all clusters
4. **Monitoring and alerting** for cluster health
5. **Disaster recovery** plans and regular testing

## Troubleshooting

### Common Issues

**Provider authentication fails:**
```bash
# Check provider configuration
displace provider test <provider-type>

# Verify cloud CLI access
aws sts get-caller-identity  # For AWS
gcloud auth list             # For GCP (when available)
az account show              # For Azure (when available)
```

**Cluster creation fails:**
```bash
# Check AWS provider configuration
displace provider aws audit

# View detailed logs
displace cluster create --verbose <cluster-name>

# Check cloud provider limits
# (varies by provider)
```

**Connectivity issues:**
```bash
# Verify kubeconfig
kubectl get nodes

# Check cluster networking
kubectl get pods -n kube-system

# Test cluster connectivity
displace cluster status <cluster-name>
```

### Getting Help

- **Documentation**: This wiki and provider-specific guides
- **Support**: Email [support@displace.tech](mailto:support@displace.tech)
- **Community**: [GitHub Discussions](https://github.com/DisplaceTech/displace-cli/discussions)
- **Issues**: [GitHub Issues](https://github.com/DisplaceTech/displace-cli/issues)

---

**Related Documentation:**
- [Quick Start Guide](Quick-Start) - Getting started with cloud deployments
- [Local Providers](Local-Providers) - Development environment setup
- [Application Templates](Templates) - Deploy applications to cloud clusters
