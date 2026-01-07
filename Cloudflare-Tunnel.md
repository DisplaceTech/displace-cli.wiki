# Cloudflare Tunnel (cloudflared)

Cloudflare Tunnel provides secure, authenticated ingress to your Kubernetes services without exposing your infrastructure to the public internet. Displace automatically installs and configures cloudflared in your clusters to leverage Cloudflare's global network for secure access.

## What is Cloudflare Tunnel?

```mermaid
flowchart LR
    subgraph internet["Internet"]
        user["User Browser"]
    end

    subgraph cloudflare["Cloudflare Edge"]
        edge["Cloudflare PoP"]
        access["Cloudflare Access<br/>(Zero Trust)"]
        waf["WAF & DDoS<br/>Protection"]
    end

    subgraph cluster["Your Kubernetes Cluster"]
        tunnel["cloudflared<br/>Pod"]
        svc["Your Service"]
        app["Application<br/>Pod"]
    end

    user -->|"HTTPS"| edge
    edge --> waf
    waf --> access
    access -->|"Encrypted Tunnel"| tunnel
    tunnel -->|"Internal Traffic"| svc
    svc --> app
```

Cloudflare Tunnel creates an encrypted connection between your Kubernetes cluster and Cloudflare's edge network, enabling you to:

- **Expose services securely** without opening firewall ports or public IP addresses
- **Protect applications** with Cloudflare's DDoS protection, WAF, and security features
- **Route traffic globally** through Cloudflare's network for improved performance
- **Enable zero-trust access** with Cloudflare Access policies
- **Manage SSL/TLS** automatically with Cloudflare-managed certificates

## Installation

### Automatic Installation

Cloudflared is **installed by default** when you create any cluster with Displace:

```bash
# Creates cluster with monitoring, ingress, and cloudflared
displace cluster create production --provider aws
```

### Disable Cloudflared

To create a cluster without cloudflared:

```bash
# Disable during cluster creation
displace cluster create production --provider aws --no-cloudflared

# Or explicitly set to false
displace cluster create production --provider aws --cloudflared=false
```

### Add to Existing Cluster

If you created a cluster without cloudflared, you can add it later:

```bash
displace cluster bootstrap production --provider aws --cloudflared
```

## Configuration

```mermaid
flowchart TB
    subgraph setup["Setup Process"]
        A["1. Create Tunnel<br/>in Cloudflare Dashboard"] --> B["2. Get Credentials<br/>(AccountTag, TunnelID, TunnelSecret)"]
        B --> C["3. Update K8s Secret<br/>cloudflared-credentials"]
        C --> D["4. Restart cloudflared<br/>Pods"]
        D --> E["5. Configure Public<br/>Hostnames"]
    end
```

After installation, cloudflared requires configuration with your Cloudflare tunnel credentials.

### Step 1: Create a Cloudflare Tunnel

1. Log in to the [Cloudflare Dashboard](https://dash.cloudflare.com)
2. Navigate to **Zero Trust** → **Networks** → **Tunnels**
3. Click **Create a tunnel**
4. Select **Cloudflared** as the connector type
5. Name your tunnel (e.g., `production-cluster`)
6. Click **Save tunnel**

### Step 2: Get Tunnel Credentials

After creating the tunnel in the dashboard, you need to get the tunnel credentials. Cloudflare provides these in two ways:

#### Option A: Extract from Dashboard Token (Recommended)

When you create a tunnel, Cloudflare shows installation instructions with a token. The token contains the credentials in encoded form.

1. In your tunnel's **Configure** tab, find the installation command
2. Copy the token value (the long string after `--token`)
3. Decode it to get the JSON credentials:

```bash
# The token is base64-encoded JSON
echo "YOUR_TOKEN_HERE" | base64 -d | jq .
```

This will output JSON like:
```json
{
  "a": "abc123...",
  "t": "xyz789...",
  "s": "uuid-here..."
}
```

Where:
- `a` = Account ID (AccountTag)
- `t` = Tunnel ID (TunnelID)
- `s` = Tunnel Secret (TunnelSecret)

**IMPORTANT:** The shortened keys (`a`, `t`, `s`) must be converted to full field names for cloudflared to authenticate properly:
- `a` → `AccountTag`
- `t` → `TunnelID`
- `s` → `TunnelSecret`

#### Option B: Use Cloudflare API (Alternative)

If you have the Cloudflare API token, you can retrieve tunnel credentials via API. See [Cloudflare API docs](https://developers.cloudflare.com/api/operations/cloudflare-tunnel-get-a-cloudflare-tunnel-token) for details.

### Step 3: Update Kubernetes Secret

Now that you have the JSON credentials, update the Kubernetes secret:

#### Using k9s (Recommended)

1. Launch k9s:
   ```bash
   k9s
   ```

2. Navigate to secrets:
   - Type `:secrets` or press `0` and select "Secrets"

3. Filter to cloudflare namespace:
   - Type `/cloudflare-tunnel` to filter

4. Edit the secret:
   - Select `cloudflared-credentials`
   - Press `e` to edit
   - Replace the placeholder JSON with your actual credentials (using **full field names**):
     ```json
     {
       "AccountTag": "your-account-id",
       "TunnelID": "your-tunnel-id",
       "TunnelSecret": "your-tunnel-secret"
     }
     ```
   - Save and exit (`:wq` in vim mode)

#### Using kubectl

```bash
# Edit the secret directly
kubectl edit secret cloudflared-credentials -n cloudflare-tunnel
# Then replace the placeholder JSON with your actual credentials
```

Or create/update the secret from a file:

```bash
# Save your credentials to a file
# IMPORTANT: Use full field names (AccountTag, TunnelID, TunnelSecret)
# NOT the shortened keys (a, t, s) from the Cloudflare token
cat > tunnel-credentials.json <<EOF
{
  "AccountTag": "your-account-id",
  "TunnelID": "your-tunnel-id",
  "TunnelSecret": "your-tunnel-secret"
}
EOF

# Update the secret
kubectl create secret generic cloudflared-credentials \
  --from-file=credentials.json=tunnel-credentials.json \
  --namespace=cloudflare-tunnel \
  --dry-run=client -o yaml | kubectl apply -f -

# Clean up credentials file
rm tunnel-credentials.json
```

### Step 4: Restart Cloudflared

After updating credentials, restart the cloudflared deployment:

```bash
kubectl rollout restart deployment cloudflared -n cloudflare-tunnel
```

Verify the pods are running:

```bash
kubectl get pods -n cloudflare-tunnel
```

Expected output:
```
NAME                          READY   STATUS    RESTARTS   AGE
cloudflared-xxxxx-yyyyy       1/1     Running   0          30s
cloudflared-xxxxx-zzzzz       1/1     Running   0          30s
```

## Exposing Services

Once cloudflared is configured, you can expose your Kubernetes services to the internet through Cloudflare.

### Configure Public Hostname

1. In the Cloudflare Dashboard, open your tunnel
2. Go to the **Public Hostname** tab
3. Click **Add a public hostname**
4. Configure the mapping:
   - **Subdomain**: Your desired subdomain (e.g., `app`)
   - **Domain**: Your Cloudflare-managed domain (e.g., `example.com`)
   - **Service Type**: `HTTP` or `HTTPS`
   - **Service URL**: Internal Kubernetes service URL

### Service URL Format

The service URL follows this pattern:
```
http://SERVICE-NAME.NAMESPACE.svc.cluster.local:PORT
```

**Examples:**

| Service | Namespace | Port | URL |
|---------|-----------|------|-----|
| myapp | default | 80 | `http://myapp.default.svc.cluster.local:80` |
| grafana | monitoring | 80 | `http://kube-prometheus-stack-grafana.monitoring.svc.cluster.local:80` |
| wordpress | wordpress-prod | 8080 | `http://wordpress.wordpress-prod.svc.cluster.local:8080` |

### Example: Exposing Grafana

To expose the Grafana monitoring dashboard:

**Public Hostname Settings:**
- Subdomain: `grafana`
- Domain: `example.com`
- Service Type: `HTTP`
- URL: `http://kube-prometheus-stack-grafana.monitoring.svc.cluster.local:80`

**Result:** Your Grafana dashboard is accessible at `https://grafana.example.com`

**Notes:**
- Cloudflare automatically provides SSL/TLS
- DNS is automatically created
- DDoS protection is enabled by default

### Example: Exposing WordPress

After deploying WordPress with Displace:

```bash
# Deploy WordPress
displace project init wordpress
displace project deploy --cluster production
```

**Public Hostname Settings:**
- Subdomain: `blog`
- Domain: `example.com`
- Service Type: `HTTP`
- URL: `http://wordpress.default.svc.cluster.local:80`

**Result:** WordPress site accessible at `https://blog.example.com`

## Security with Cloudflare Access

Protect your applications with zero-trust access policies.

### Enable Cloudflare Access

1. In Cloudflare Dashboard, navigate to **Zero Trust** → **Access** → **Applications**
2. Click **Add an application**
3. Select **Self-hosted**
4. Configure application:
   - **Application name**: Your app name
   - **Domain**: The public hostname (e.g., `grafana.example.com`)
   - **Session duration**: How long users stay authenticated

### Access Policies

Create policies to control who can access your application:

**Allow by Email Domain:**
```
Policy: Allow
Include: Emails ending in @yourcompany.com
```

**Require Multi-Factor Authentication:**
```
Policy: Allow
Include: Emails ending in @yourcompany.com
Require: Login Methods → One-time PIN
```

**Block Specific Countries:**
```
Policy: Block
Include: Country → [Select countries]
```

**Example: Protecting Grafana Dashboard**

1. Application domain: `grafana.example.com`
2. Policy 1 (Allow):
   - Include: Emails ending in `@yourcompany.com`
   - Require: One-time PIN (MFA)
3. Policy 2 (Block):
   - Include: IP ranges outside your office network

Result: Only company employees with MFA can access Grafana.

## Monitoring and Troubleshooting

### Check Cloudflared Status

```bash
# View pods
kubectl get pods -n cloudflare-tunnel

# Check logs
kubectl logs -n cloudflare-tunnel deployment/cloudflared

# View recent events
kubectl get events -n cloudflare-tunnel --sort-by='.lastTimestamp'
```

### Common Issues

#### "Unauthorized: Failed to get tunnel" Errors

**Symptoms:**
```bash
$ kubectl logs -n cloudflare-tunnel deployment/cloudflared
ERR Register tunnel error from server side error="Unauthorized: Failed to get tunnel"
ERR failed to serve incoming request error="Unauthorized: Failed to get tunnel"
```

**Cause:** Incorrect credential format - credentials are using shortened keys (`a`, `t`, `s`) instead of full field names (`AccountTag`, `TunnelID`, `TunnelSecret`)

**Solution:**

1. Check current credentials format:
   ```bash
   kubectl get secret cloudflared-credentials -n cloudflare-tunnel -o jsonpath='{.data.credentials\.json}' | base64 -d
   ```

2. If you see shortened keys like `{"a":"...","t":"...","s":"..."}`, convert them to full field names:
   ```bash
   # Replace the values with your actual credentials
   kubectl create secret generic cloudflared-credentials \
     --from-literal='credentials.json={"AccountTag":"your-account-id","TunnelID":"your-tunnel-id","TunnelSecret":"your-tunnel-secret"}' \
     --namespace=cloudflare-tunnel --dry-run=client -o yaml | kubectl apply -f -
   ```

3. Restart deployment:
   ```bash
   kubectl rollout restart deployment cloudflared -n cloudflare-tunnel
   ```

4. Verify tunnel connection:
   ```bash
   # Wait a few seconds, then check logs
   kubectl logs -n cloudflare-tunnel deployment/cloudflared
   # You should see "Registered tunnel connection" messages
   ```

#### Pods in CrashLoopBackOff

**Symptoms:**
```bash
$ kubectl get pods -n cloudflare-tunnel
NAME                          READY   STATUS             RESTARTS   AGE
cloudflared-xxxxx-yyyyy       0/1     CrashLoopBackOff   5          3m
```

**Cause:** Invalid or missing tunnel credentials

**Solution:**
```bash
# Check logs for specific error
kubectl logs -n cloudflare-tunnel deployment/cloudflared

# Verify secret exists and has correct format
kubectl get secret cloudflared-credentials -n cloudflare-tunnel -o yaml

# Update credentials (see Step 3 above)
# Then restart
kubectl rollout restart deployment cloudflared -n cloudflare-tunnel
```

#### Tunnel Connected but Routes Not Working

**Symptoms:**
- Cloudflared pods are running
- Routes configured in Cloudflare Dashboard
- Services not accessible

**Common Causes:**
1. **Incorrect Service URL**: Verify service name, namespace, and port
2. **Service Not Running**: Check if the target service is running
3. **Network Policy**: Network policies blocking cloudflared

**Solutions:**

```bash
# Verify service exists and has endpoints
kubectl get svc -A | grep your-service
kubectl get endpoints -n namespace service-name

# Test service internally
kubectl run -it --rm debug --image=curlimages/curl --restart=Never -- \
  curl -v http://service-name.namespace.svc.cluster.local:port

# Check cloudflared can reach service
kubectl exec -it -n cloudflare-tunnel deployment/cloudflared -- \
  wget -O- http://service-name.namespace.svc.cluster.local:port
```

#### Connection Timeouts or 502 Errors

**Cause:** Service not responding or networking issues

**Solution:**

1. Verify the service is running:
   ```bash
   kubectl get pods -n namespace
   kubectl describe pod pod-name -n namespace
   ```

2. Check service selector matches pod labels:
   ```bash
   kubectl get svc service-name -n namespace -o yaml
   kubectl get pods -n namespace --show-labels
   ```

3. Test service endpoint:
   ```bash
   kubectl get endpoints service-name -n namespace
   ```

### Scaling Cloudflared

Default configuration:
- **Cloud clusters**: 2 replicas (high availability)
- **Local clusters**: 1 replica

To scale up:

```bash
kubectl scale deployment cloudflared -n cloudflare-tunnel --replicas=3
```

**Note:** Multiple replicas provide high availability, not load balancing. If one replica fails, connections automatically fail over to healthy replicas.

### Resource Usage

Cloudflared is lightweight by default:

```yaml
resources:
  requests:
    cpu: 10m
    memory: 20Mi
  limits:
    cpu: 100m
    memory: 100Mi
```

To modify resource limits:

```bash
kubectl edit deployment cloudflared -n cloudflare-tunnel
```

## Advanced Configuration

### Custom Tunnel Configuration

You can customize the cloudflared deployment with Helm values:

```bash
# Create custom values file
cat > cloudflared-values.yaml <<EOF
replicaCount: 3
resources:
  requests:
    cpu: 20m
    memory: 40Mi
  limits:
    cpu: 200m
    memory: 200Mi
EOF

# Upgrade deployment
helm upgrade cloudflared community-charts/cloudflared \
  -n cloudflare-tunnel \
  -f cloudflared-values.yaml
```

### Network Policies

Restrict cloudflared egress to Cloudflare IPs only:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: cloudflared-egress
  namespace: cloudflare-tunnel
spec:
  podSelector:
    matchLabels:
      app: cloudflared
  policyTypes:
  - Egress
  egress:
  - to:
    - ipBlock:
        cidr: 198.41.192.0/24  # Cloudflare IP range
    ports:
    - protocol: TCP
      port: 443
```

### DNS with external-dns

Automatically create DNS records using external-dns:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
  annotations:
    external-dns.alpha.kubernetes.io/hostname: app.example.com
spec:
  selector:
    app: my-app
  ports:
  - port: 80
```

## Best Practices

### Security

1. **Rotate Credentials Regularly**
   - Generate new tunnel credentials quarterly
   - Update the Kubernetes secret
   - Restart cloudflared pods

2. **Use Cloudflare Access**
   - Always protect admin interfaces (Grafana, etc.)
   - Require MFA for sensitive applications
   - Implement device posture checks for production

3. **Restrict Secret Access**
   ```bash
   # Limit who can read secrets
   kubectl create role secret-reader \
     --verb=get,list \
     --resource=secrets \
     --namespace=cloudflare-tunnel
   ```

4. **Enable Audit Logging**
   - Monitor access to cloudflared secrets
   - Track tunnel configuration changes
   - Review Cloudflare Access logs

### Monitoring

1. **Set Up Alerts**
   - Alert on cloudflared pod failures
   - Monitor tunnel connection status
   - Track HTTP error rates in Cloudflare

2. **Dashboard Metrics**
   - Cloudflare Analytics for traffic patterns
   - Kubernetes metrics for pod health
   - Application-specific metrics

3. **Log Aggregation**
   ```bash
   # Stream logs to monitoring system
   kubectl logs -f -n cloudflare-tunnel deployment/cloudflared
   ```

### Operations

1. **Automate Credential Updates**
   - Use secrets management tools (Vault, etc.)
   - Script credential rotation
   - Test failover scenarios

2. **Document Public Hostnames**
   - Maintain list of exposed services
   - Document access policies
   - Track DNS records

3. **Test Disaster Recovery**
   - Practice recreating tunnels
   - Verify backup credentials work
   - Test failover to secondary tunnels

## Uninstalling Cloudflared

To remove cloudflared from a cluster:

```bash
# Uninstall Helm release
helm uninstall cloudflared -n cloudflare-tunnel

# Delete namespace (removes all resources)
kubectl delete namespace cloudflare-tunnel

# Clean up Cloudflare Dashboard
# 1. Delete public hostnames
# 2. Delete tunnel
# 3. Remove DNS records (if manually created)
```

## Additional Resources

- **[Cloudflare Tunnel Documentation](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)** - Official Cloudflare guide
- **[Cloudflare Access Documentation](https://developers.cloudflare.com/cloudflare-one/applications/)** - Zero-trust access policies
- **[Community Helm Chart](https://artifacthub.io/packages/helm/community-charts/cloudflared)** - Chart documentation
- **[Displace GitHub](https://github.com/DisplaceTech/displace-cli)** - Report issues or contribute

## Need Help?

- **Integration Issues**: Check [Troubleshooting](Troubleshooting) guide
- **Cloudflare Questions**: Visit [Cloudflare Community](https://community.cloudflare.com/)
- **Displace Support**: Contact [support@displace.tech](mailto:support@displace.tech)

---

*Secure ingress made simple with Cloudflare Tunnel and Displace*
