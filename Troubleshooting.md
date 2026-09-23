# Troubleshooting Guide

This guide covers common issues and solutions when using the Displace CLI.

There is no account or subscription of any kind — every provider, template,
and MCP tool is available to everyone. If you see errors referencing
`displace auth`, an "access denied" message for a provider, or a tier
name, you're on a CLI version older than 3.0.0; run `displace update`.

## Provider Configuration Issues

### Problem: AWS provider not configured

**Symptoms:**
- `❌ AWS credentials validation failed`
- Provider test fails with credential errors

**Solutions:**
1. **Configure AWS credentials:**
   ```bash
   displace provider aws configure
   ```

2. **Check AWS CLI configuration:**
   ```bash
   aws sts get-caller-identity
   ```

3. **Verify IAM permissions** - ensure your AWS user/role has EKS permissions

### Problem: GCP provider not configured

**Symptoms:**
- `❌ GCP credentials validation failed`
- Service account authentication issues

**Solutions:**
1. **Configure GCP service account:**
   ```bash
   displace provider gcp configure
   ```

2. **Ensure service account has GKE permissions:**
   - `container.clusters.*`
   - `container.operations.*`
   - `iam.serviceAccounts.actAs`

### Problem: Provider test failures

**Symptoms:**
- `⚠️ Could not list clusters: permission denied`
- Connectivity issues to cloud provider APIs

**Diagnosis Steps:**
1. **Test provider access:**
   ```bash
   displace provider test aws
   displace provider test gcp
   displace provider test local
   ```

2. **Check network connectivity:**
   ```bash
   curl -I https://eks.amazonaws.com  # AWS
   curl -I https://container.googleapis.com  # GCP
   ```

3. **Validate credentials manually:**
   ```bash
   aws sts get-caller-identity  # AWS
   gcloud auth list             # GCP
   ```

## Cluster Management Issues

### Problem: Cluster not found

**Symptoms:**
- `cluster 'myapp' not found in any provider`
- Cluster commands fail even though cluster exists

**Solutions:**
1. **Specify provider explicitly:**
   ```bash
   displace cluster status myapp --provider aws
   ```

2. **Check cluster across all providers:**
   ```bash
   displace cluster list
   ```

3. **Verify provider access:**
   ```bash
   displace provider list
   ```

### Problem: Cluster creation fails for a provider

**Solutions:**
1. **Check the provider is configured:**
   ```bash
   displace provider list
   ```

2. **Create local cluster for development:**
   ```bash
   displace install  # Sets up local k3d cluster
   ```

### Problem: Cluster destroy blocked

**If destroy fails:**
1. **Try with force flag:**
   ```bash
   displace cluster destroy myapp --force
   ```

2. **Use dry-run to see what would be destroyed:**
   ```bash
   displace cluster destroy myapp --dry-run
   ```

3. **Contact support** if destroy is blocked - this should never happen

## General Debugging

### Enable Verbose Output

For detailed error information:
```bash
displace --verbose provider list
displace --debug cluster create myapp
```

### Check Configuration

**View current configuration:**
```bash
displace status
```

**Check provider configuration:**
```bash
displace provider list --json
```

### Clear Cache and Restart

**If experiencing persistent issues:**
```bash
# Clear local cache (if needed)
rm -rf ~/.displace/cache/
```

## Provider-Specific Troubleshooting

### AWS Issues

**Common Problems:**
- **Credential errors**: Check `~/.aws/credentials` and `~/.aws/config`
- **Region issues**: Specify region with `--region us-west-2`
- **Permission errors**: Ensure IAM user has EKS full access

**Debug Commands:**
```bash
aws sts get-caller-identity
aws eks list-clusters --region us-west-2
displace provider test aws
```

### GCP Issues

**Common Problems:**
- **Service account key**: Ensure JSON key file is valid
- **Project access**: Verify project ID and permissions
- **API enablement**: Enable Container API and Kubernetes Engine API

**Debug Commands:**
```bash
gcloud auth list
gcloud projects list
gcloud container clusters list
displace provider test gcp
```

### Local Issues

**Common Problems:**
- **Docker not running**: Ensure Docker Desktop is running
- **k3d not installed**: Install via `displace install`
- **Port conflicts**: k3d uses ports 80, 443, 6443

**Debug Commands:**
```bash
docker ps
k3d cluster list
displace provider test local
```

## Getting Help

### Check Status
```bash
displace status  # Overall system status
displace provider list  # Provider status
```

### Escalation Path

1. **Check this troubleshooting guide**
2. **Enable verbose output** for detailed error information
3. **Search GitHub issues**: [DisplaceTech/displace-cli/issues](https://github.com/DisplaceTech/displace-cli/issues)
4. **Contact support**: [support@displace.tech](mailto:support@displace.tech)

### Include in Support Requests

When contacting support, please include:

```bash
# System information
displace version
displace status

# Provider status
displace provider list

# Error output with verbose flag
displace --verbose [failing-command]
```

---

## Quick Reference

### Common Commands

```bash
# Provider management
displace provider list
displace provider test <provider-type>

# Cluster operations
displace cluster list
displace cluster create <name> --provider <provider>
displace cluster destroy <name>

# System status
displace status
displace --version
```

*Need more help? Contact [support@displace.tech](mailto:support@displace.tech)*
