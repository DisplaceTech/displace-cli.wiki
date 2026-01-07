# Container Registry Commands

This guide covers the `displace registry` commands for managing container registries in your Displace clusters. For architectural overview and concepts, see [Container Registry](Container-Registry).

## Overview

```mermaid
flowchart LR
    subgraph commands["Registry Commands"]
        create["displace registry create"]
        status["displace registry status"]
        push["displace registry push"]
        list["displace registry list"]
        delete["displace registry delete"]
    end

    subgraph registry["k3d Registry"]
        images["Container Images"]
    end

    create -->|"Creates"| registry
    status -->|"Checks"| registry
    push -->|"Uploads"| images
    list -->|"Queries"| images
    delete -->|"Removes"| registry
```

## Command Reference

### displace registry create

Creates a new local k3d container registry for development.

**Syntax:**
```bash
displace registry create [name] [flags]
```

**Flags:**
| Flag | Description | Default |
|------|-------------|---------|
| `--port` | Port for the registry | `5000` |

**Examples:**

```bash
# Create default registry
displace registry create
```

**Expected output:**
```
Creating registry: displace-registry
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✓ Registry created successfully

Name:     k3d-displace-registry
Endpoint: k3d-displace-registry:5000
Port:     5000
Status:   running

To use this registry with a new cluster:
  k3d cluster create my-cluster --registry-use k3d-displace-registry:5000

To push images:
  displace registry push <image>
```

```bash
# Create registry with custom name
displace registry create my-registry

# Create registry on different port
displace registry create --port 5001
```

---

### displace registry status

Shows the status and configuration of your container registry.

**Syntax:**
```bash
displace registry status [flags]
```

**Flags:**
| Flag | Description |
|------|-------------|
| `--json` | Output in JSON format |

**Examples:**

```bash
displace registry status
```

**Expected output:**
```
Registry Status: k3d-displace-registry
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Type:      k3d (local)
Endpoint:  k3d-displace-registry:5000
Port:      5000
Status:    ✓ running
Images:    12

To push images:
  displace registry push <image>

Or manually:
  docker tag <image> localhost:5000/<image>
  docker push localhost:5000/<image>
```

```bash
# JSON output for scripting
displace registry status --json
```

**JSON output:**
```json
{
  "name": "k3d-displace-registry",
  "type": "k3d",
  "endpoint": "k3d-displace-registry:5000",
  "port": 5000,
  "status": "running"
}
```

---

### displace registry push

Pushes a local Docker image to the cluster's container registry.

**Syntax:**
```bash
displace registry push <image> [flags]
```

**Flags:**
| Flag | Description |
|------|-------------|
| `--cluster` | Target cluster (default: current context) |

**Examples:**

```bash
# Push image with default tag
displace registry push myapp
```

**Expected output:**
```
Pushing myapp to registry: k3d-displace-registry
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Tagging image for localhost:5000...

✓ Successfully pushed myapp

Image available at:
  From host:    localhost:5000/myapp:latest
  From cluster: k3d-displace-registry:5000/myapp:latest
```

```bash
# Push with specific tag
displace registry push myapp:v1.0.0

# Push to specific cluster's registry
displace registry push myapp --cluster production
```

**Behind the scenes:**
1. Tags your local image for the registry endpoint
2. Pushes to `localhost:5000/<image>` (for local k3d)
3. Image becomes available at `k3d-displace-registry:5000/<image>` inside the cluster

---

### displace registry list

Lists all container images stored in the registry.

**Syntax:**
```bash
displace registry list [flags]
```

**Flags:**
| Flag | Description |
|------|-------------|
| `--json` | Output in JSON format |

**Examples:**

```bash
displace registry list
```

**Expected output:**
```
Images in registry: k3d-displace-registry
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
REPOSITORY                     TAGS
------------------------------------------------------------
myapp                          latest, v1.0.0, v1.0.1
wordpress                      6.4, latest
laravel-app                    dev, main
static-site                    latest
```

```bash
# JSON output for scripting
displace registry list --json
```

**JSON output:**
```json
[
  {
    "repository": "myapp",
    "tags": ["latest", "v1.0.0", "v1.0.1"]
  },
  {
    "repository": "wordpress",
    "tags": ["6.4", "latest"]
  }
]
```

---

### displace registry delete

Deletes a local k3d container registry.

**Syntax:**
```bash
displace registry delete <name> [flags]
```

**Flags:**
| Flag | Short | Description |
|------|-------|-------------|
| `--force` | `-f` | Skip confirmation prompt |

**Examples:**

```bash
# Delete with confirmation
displace registry delete displace-registry
```

**Expected output:**
```
Are you sure you want to delete registry 'displace-registry'? (y/N): y
Deleting registry: displace-registry
✓ Registry deleted successfully
```

```bash
# Force delete without confirmation
displace registry delete displace-registry --force
```

> **Warning:** Deleting a registry removes all stored images permanently.

---

## Common Workflows

### Initial Setup

When you run `displace install`, a registry is created automatically:

```bash
# Registry is created during installation
displace install

# Verify registry exists
displace registry status
```

### Build and Push Workflow

```mermaid
flowchart LR
    build["docker build"] --> tag["docker tag"]
    tag --> push["displace registry push"]
    push --> deploy["displace project deploy"]
```

```bash
# Build your application
docker build -t myapp:latest .

# Push to cluster registry
displace registry push myapp:latest

# Deploy (image is pulled from registry)
displace project deploy --cluster displace-local
```

### Template Integration

Templates include Makefile targets that handle registry operations:

```bash
# In a template project directory
make build    # Build Docker image
make push     # Push to registry
make deploy   # Deploy to cluster

# Or all at once
make build push deploy
```

### Using Images in Kubernetes Manifests

Reference images from the cluster registry in your manifests:

```yaml
apiVersion: apps/v1
kind: Deployment
spec:
  template:
    spec:
      containers:
      - name: app
        # Use the cluster-internal endpoint
        image: k3d-displace-registry:5000/myapp:latest
        imagePullPolicy: Always
```

> **Important:** Use `k3d-displace-registry:5000` (not `localhost:5000`) in Kubernetes manifests. Pods resolve this to the registry container via k3d networking.

---

## Best Practices

### Image Tagging

```bash
# Use semantic versioning
displace registry push myapp:v1.0.0

# Include git SHA for traceability
displace registry push myapp:$(git rev-parse --short HEAD)

# Always push :latest for convenience
displace registry push myapp:latest
displace registry push myapp:v1.0.0
```

### Regular Cleanup

Images accumulate over time. Clean up periodically:

```bash
# Check current images
displace registry list

# For complete cleanup, recreate the registry
displace registry delete displace-registry --force
displace registry create displace-registry
```

### CI/CD Integration

```bash
#!/bin/bash
# Example CI script

# Build with unique tag
IMAGE_TAG="${CI_COMMIT_SHA:-latest}"
docker build -t myapp:$IMAGE_TAG .

# Push to registry
displace registry push myapp:$IMAGE_TAG

# Update deployment
kubectl set image deployment/myapp \
  app=k3d-displace-registry:5000/myapp:$IMAGE_TAG
```

---

## Troubleshooting

### Registry Not Found

**Error:**
```
No registries found. Create one with: displace registry create
```

**Solution:**
```bash
# Create the default registry
displace registry create displace-registry

# If cluster exists, connect it to the registry
# (requires cluster recreation for k3d)
k3d cluster delete displace-local
displace cluster create displace-local --provider local
```

### Push Fails

**Error:**
```
failed to push image: ...
```

**Solutions:**

1. **Check registry is running:**
   ```bash
   displace registry status
   docker ps | grep registry
   ```

2. **Verify image exists locally:**
   ```bash
   docker images | grep myapp
   ```

3. **Check Docker daemon:**
   ```bash
   docker info
   ```

4. **Restart registry if needed:**
   ```bash
   docker restart k3d-displace-registry
   ```

### Image Not Found in Cluster

**Error in pod:**
```
Failed to pull image "k3d-displace-registry:5000/myapp:latest": ...
```

**Solutions:**

1. **Verify image was pushed:**
   ```bash
   displace registry list
   ```

2. **Check image reference in manifest:**
   ```yaml
   # Correct (cluster-internal)
   image: k3d-displace-registry:5000/myapp:latest

   # Wrong (host-only)
   image: localhost:5000/myapp:latest
   ```

3. **Test registry from inside cluster:**
   ```bash
   kubectl run test --rm -it --image=busybox -- \
     wget -qO- http://k3d-displace-registry:5000/v2/_catalog
   ```

### Registry Status Shows "Not Running"

**Solution:**
```bash
# Check Docker container
docker ps -a | grep registry

# Start if stopped
docker start k3d-displace-registry

# Or recreate
displace registry delete displace-registry --force
displace registry create displace-registry
```

---

## Future Commands

The following commands are planned for future releases:

| Command | Description | Status |
|---------|-------------|--------|
| `displace registry health` | Health check with detailed diagnostics | Planned |
| `displace registry gc` | Garbage collection for unused images | Planned |
| `displace registry prune` | Remove old/unused image tags | Planned |

---

## Related Documentation

- [Container Registry](Container-Registry) - Architecture and concepts
- [Getting Started](Getting-Started) - Initial setup including registry
- [Application Templates](Templates) - Using registry with templates
- [Local Providers](Local-Providers) - Local development setup
