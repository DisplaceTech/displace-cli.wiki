# Google Cloud Platform (GCP) Setup Guide

This step-by-step guide walks you through setting up Google Cloud Platform to work with Displace. No prior GCP experience required.

> **Subscription Required**: GCP provider access requires a paid Displace subscription. Local development is always free.

## What You'll Need

Before starting, you'll need:
- A Google account (Gmail works fine)
- A credit card for GCP account verification (you won't be charged during free trial)
- About 15-20 minutes to complete setup

## What We're Setting Up

To use Displace with Google Cloud, you need:
1. **GCP Account** - Your Google Cloud account
2. **Project** - A container for your cloud resources
3. **Service Account** - A special account that Displace uses to manage resources
4. **Service Account Key** - A JSON file that proves Displace is allowed to act as that account
5. **Enabled APIs** - Permissions for GCP to create Kubernetes clusters

Don't worry - we'll walk through each step!

---

## Step 1: Create a Google Cloud Account

If you already have a GCP account, skip to Step 2.

1. Go to [cloud.google.com](https://cloud.google.com)
2. Click **Get started for free** or **Start free**
3. Sign in with your Google account
4. Follow the prompts to:
   - Accept the terms of service
   - Select your country
   - Enter payment information (required for verification, but you won't be charged)

**What you should see:** The Google Cloud Console dashboard

> **Free Trial**: New GCP accounts get $300 in credits valid for 90 days. This is more than enough to test Displace clusters.

---

## Step 2: Create a Project

Projects are containers that hold all your GCP resources. Each Displace deployment should typically have its own project.

1. In the Google Cloud Console, click the **project dropdown** at the top of the page (it might say "Select a project" or show an existing project name)

2. In the popup window, click **New Project** (top right)

3. Fill in the project details:
   - **Project name**: Something descriptive like `displace-production` or `my-app-cluster`
   - **Organization**: Leave as default (or select your organization if you have one)
   - **Location**: Leave as default

4. Click **Create**

5. Wait for the notification that says "Create Project: [your-project-name]" - this takes about 30 seconds

6. Click **Select Project** in the notification, or use the project dropdown to switch to your new project

**What you should see:** The project name appears in the dropdown at the top of the console

> **Important**: Note down your **Project ID** (shown below the project name in the dropdown). It looks something like `displace-production-123456`. You'll need this later.

---

## Step 3: Enable Required APIs

APIs are services that allow Displace to create and manage Kubernetes clusters. You need to enable three APIs.

### Enable Kubernetes Engine API

1. In the left sidebar, click **APIs & Services** > **Library**
   - If you don't see the sidebar, click the hamburger menu (three horizontal lines) at the top left

2. In the search box, type `Kubernetes Engine API`

3. Click on **Kubernetes Engine API** in the results

4. Click the blue **Enable** button

5. Wait for the API to enable (about 30 seconds)

**What you should see:** The button changes to "Manage" and you see API details

### Enable Compute Engine API

1. Click **APIs & Services** > **Library** again (or use the back button)

2. Search for `Compute Engine API`

3. Click on **Compute Engine API**

4. Click **Enable**

5. Wait for completion

**What you should see:** "Manage" button appears

### Enable Cloud Resource Manager API

1. Go back to **APIs & Services** > **Library**

2. Search for `Cloud Resource Manager API`

3. Click on **Cloud Resource Manager API**

4. Click **Enable**

**What you should see:** All three APIs now show "Manage" instead of "Enable"

> **Tip**: If you prefer using the command line, you can enable all APIs at once:
> ```bash
> gcloud services enable container.googleapis.com compute.googleapis.com cloudresourcemanager.googleapis.com
> ```

---

## Step 4: Create a Service Account

A service account is like a robot user that Displace uses to manage your cluster. This is more secure than using your personal credentials.

1. In the left sidebar, click **IAM & Admin** > **Service Accounts**

2. Click **+ Create Service Account** at the top

3. Fill in the service account details:
   - **Service account name**: `displace-cli`
   - **Service account ID**: This auto-fills based on the name
   - **Description**: `Service account for Displace CLI cluster management`

4. Click **Create and Continue**

**What you should see:** The "Grant this service account access to project" section appears

---

## Step 5: Assign IAM Roles

IAM roles determine what the service account can do. Displace needs four specific roles to manage Kubernetes clusters.

You should still be on the service account creation page from Step 4.

1. Click the **Select a role** dropdown

2. Search for and select: **Kubernetes Engine Admin**
   - This allows creating and managing GKE clusters

3. Click **+ Add Another Role**

4. Search for and select: **Compute Admin**
   - This allows managing the virtual machines that run your cluster

5. Click **+ Add Another Role**

6. Search for and select: **Service Account User**
   - This allows the service account to act on behalf of other accounts

7. Click **+ Add Another Role**

8. Search for and select: **Service Usage Admin**
   - This allows enabling additional APIs if needed

9. Click **Continue**

10. Skip the "Grant users access" section (just click **Done**)

**What you should see:** Your new service account appears in the list with email like `displace-cli@your-project-id.iam.gserviceaccount.com`

### Summary of Roles

| Role | What It Does |
|------|--------------|
| Kubernetes Engine Admin | Create, update, delete GKE clusters |
| Compute Admin | Manage VMs, networks, firewalls for clusters |
| Service Account User | Run operations as the service account |
| Service Usage Admin | Enable additional GCP APIs |

---

## Step 6: Download the Service Account Key

The key file is how Displace proves it's authorized to use your service account.

1. In the Service Accounts list, click on the service account you just created (`displace-cli@...`)

2. Click the **Keys** tab

3. Click **Add Key** > **Create new key**

4. Select **JSON** as the key type

5. Click **Create**

6. The key file automatically downloads to your computer

**What you should see:** A file named something like `your-project-id-abc123def456.json` in your Downloads folder

> **Security Warning**: This JSON file is like a password. Anyone with this file can manage your GCP resources.
> - **Never** commit this file to git
> - **Never** share it publicly
> - Store it in a secure location
> - Displace will store it safely in `~/.displace/providers/`

---

## Step 7: Configure Displace

Now you're ready to connect Displace to your GCP account.

1. Open your terminal

2. Run the GCP configuration command:
   ```bash
   displace provider gcp configure
   ```

3. When prompted, provide:
   - **Service Account Key**: Enter the full path to your downloaded JSON file
     - Example: `/home/yourname/Downloads/displace-production-123456-abc123.json`
     - Or drag and drop the file into the terminal (on some systems)

   - **Project ID**: Enter your project ID
     - Example: `displace-production-123456`
     - Find this in the GCP Console project dropdown

   - **Default Region**: Choose a region close to your users
     - Examples: `us-central1`, `us-west1`, `europe-west1`, `asia-east1`

**What you should see:**
```
✅ GCP provider configured successfully
   Project: displace-production-123456
   Region: us-central1
```

---

## Step 8: Test Your Configuration

Verify everything is working:

```bash
# Test the provider connection
displace provider test gcp
```

**What you should see:**
```
✅ GCP provider test successful
   - Credentials valid
   - APIs enabled
   - Permissions verified
```

If you see any errors, check the Troubleshooting section below.

---

## Step 9: Create Your First Cluster

You're ready to create a Kubernetes cluster!

```bash
# Create a cluster named "my-cluster"
displace cluster create my-cluster --provider gcp
```

This will:
1. Create a VPC network for your cluster
2. Set up subnets and firewall rules
3. Create a GKE cluster with your specified configuration
4. Configure kubectl to connect to the cluster
5. Install monitoring and ingress components

**Wait time**: Cluster creation takes 5-10 minutes.

**What you should see:**
```
Creating cluster 'my-cluster' on GCP...
✅ VPC network created
✅ Subnets configured
✅ GKE cluster created
✅ Node pool ready
✅ Kubectl configured
✅ Monitoring installed
✅ Ingress controller installed

Cluster 'my-cluster' is ready!
```

---

## Understanding GCP Costs

GCP charges for resources your cluster uses. Here's what to expect:

### Free Tier Benefits
- GKE cluster management fee: **Free** for one zonal cluster
- New accounts: **$300 credit** for 90 days

### Typical Costs

| Resource | Approximate Cost |
|----------|------------------|
| e2-medium node (2 vCPU, 4GB) | ~$25/month |
| e2-small node (2 vCPU, 2GB) | ~$15/month |
| Persistent disk (10GB) | ~$0.40/month |
| Network egress | Varies by usage |

### Cost-Saving Tips

1. **Destroy clusters when not in use**:
   ```bash
   displace cluster destroy my-cluster
   ```

2. **Use smaller node types for development**:
   ```bash
   displace cluster create dev-cluster --provider gcp --node-type e2-small
   ```

3. **Reduce node count**:
   ```bash
   displace cluster create dev-cluster --provider gcp --node-count 1
   ```

4. **Set up billing alerts** in GCP Console > Billing > Budgets & alerts

---

## Troubleshooting

### "Permission denied" or "403 Forbidden"

**Cause**: Service account missing required roles.

**Solution**:
1. Go to **IAM & Admin** > **IAM** in GCP Console
2. Find your service account
3. Click the pencil icon to edit
4. Verify all four roles are assigned
5. Click Save

### "API not enabled" errors

**Cause**: Required GCP APIs not enabled.

**Solution**:
1. Go to **APIs & Services** > **Library**
2. Search for the API mentioned in the error
3. Click Enable
4. Wait 1-2 minutes for propagation

### "Quota exceeded"

**Cause**: GCP limits how many resources you can create per region.

**Solution**:
1. Try a different region:
   ```bash
   displace provider gcp configure  # Choose different region
   ```
2. Or request a quota increase in GCP Console > IAM & Admin > Quotas

### "Invalid credentials" or "Could not load credentials"

**Cause**: JSON key file not found or corrupted.

**Solution**:
1. Verify the file path is correct
2. Try downloading a new key from GCP Console
3. Ensure the file hasn't been modified

### "Project not found"

**Cause**: Wrong project ID or project deleted.

**Solution**:
1. Double-check your project ID in GCP Console
2. Ensure you're using the Project ID, not Project Name
3. Project ID format: `project-name-123456`

### Cluster creation stuck

**Cause**: GCP is processing the request (can take up to 15 minutes).

**Solution**:
1. Check cluster status:
   ```bash
   displace cluster status my-cluster --provider gcp
   ```
2. Check GCP Console > Kubernetes Engine for more details
3. If truly stuck after 20 minutes, destroy and recreate

---

## Security Best Practices

1. **Protect your JSON key**
   - Store in a secure location
   - Never commit to git repositories
   - Consider rotating keys periodically

2. **Use project isolation**
   - Create separate projects for production vs development
   - Limits blast radius if credentials are compromised

3. **Enable audit logging**
   - Go to **IAM & Admin** > **Audit Logs**
   - Enable logging for GKE operations

4. **Review access regularly**
   - Periodically check who has access to your project
   - Remove unused service accounts

---

## Cleaning Up

When you're done testing or want to remove resources:

### Delete a Cluster
```bash
displace cluster destroy my-cluster --provider gcp
```

### Delete the Service Account (if no longer needed)
1. Go to **IAM & Admin** > **Service Accounts**
2. Click the checkbox next to `displace-cli`
3. Click **Delete** at the top
4. Confirm deletion

### Delete the Project (removes everything)
1. Go to **IAM & Admin** > **Settings**
2. Click **Shut down**
3. Enter the project ID to confirm
4. Click **Shut down**

> **Warning**: Deleting a project removes all resources and cannot be undone!

---

## Next Steps

Now that GCP is configured:

1. **Deploy an application**:
   ```bash
   mkdir my-app && cd my-app
   displace project init wordpress
   displace project deploy --cluster my-cluster
   ```

2. **Set up Cloudflare Tunnel** for secure access:
   - See [Cloudflare Tunnel Guide](Cloudflare-Tunnel)

3. **Learn about monitoring**:
   - Access Grafana dashboards
   - Set up alerts

---

## Quick Reference

### Commands
```bash
# Configure GCP provider
displace provider gcp configure

# Test configuration
displace provider test gcp

# Create cluster
displace cluster create my-cluster --provider gcp

# Check cluster status
displace cluster status my-cluster --provider gcp

# Destroy cluster
displace cluster destroy my-cluster --provider gcp
```

### Required IAM Roles
- Kubernetes Engine Admin
- Compute Admin
- Service Account User
- Service Usage Admin

### Required APIs
- Kubernetes Engine API
- Compute Engine API
- Cloud Resource Manager API

---

**Related Documentation:**
- [Cloud Providers Overview](Cloud-Providers)
- [AWS Setup Guide](AWS-Setup)
- [Quick Start Guide](Quick-Start)
- [Troubleshooting](Troubleshooting)
