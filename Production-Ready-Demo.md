Below is a **complete, production-ready Terraform module** that:

1. **Reserves a static IP**  
2. **Creates a secure Ubuntu VM** with your startup script  
3. **Sets up firewall rules** for HTTP/HTTPS  
4. **Installs the Ops Agent** for monitoring (Technical Support)  
5. **Integrates with GitHub** via **Cloud Build CI/CD** to auto-deploy on `git push`

---

## 📁 Project Structure
```bash
gcp-demo-app/
├── main.tf                 # Core GCP resources
├── variables.tf            # Input variables
├── outputs.tf              # Outputs (e.g., IP address)
├── startup.sh              # Your startup script
├── cloudbuild.yaml         # CI/CD pipeline
└── README.md
```

---

## 🔧 Step 1: `startup.sh`
Place this in your repo root:
```bash
#!/bin/bash
apt-get update
apt-get install -y nginx ssl-cert

INSTANCE_NAME=$(curl -s "http://metadata.google.internal/computeMetadata/v1/instance/name" -H "Metadata-Flavor: Google")
ZONE=$(curl -s "http://metadata.google.internal/computeMetadata/v1/instance/zone" -H "Metadata-Flavor: Google" | awk -F/ '{print $4}')

cat > /var/www/html/index.html << HTML
<!DOCTYPE html>
<html>
<head><title>GCP Demo App</title></head>
<body>
<h1>✅ GCP Demo: Secure Web App</h1>
<p><strong>Instance:</strong> $INSTANCE_NAME</p>
<p><strong>Zone:</strong> $ZONE</p>
<p><em>Deployed via Terraform + GitHub CI/CD</em></p>
</body>
</html>
HTML

make-ssl-cert generate-default-snakeoil --force-overwrite
cp /etc/ssl/certs/ssl-cert-snakeoil.pem /etc/ssl/certs/nginx-selfsigned.crt
cp /etc/ssl/private/ssl-cert-snakeoil.key /etc/ssl/private/nginx-selfsigned.key

cat > /etc/nginx/sites-available/default << NGINX
server {
    listen 80;
    root /var/www/html;
    index index.html;
    location / {
        try_files \$uri \$uri/ =404;
    }
}
server {
    listen 443 ssl;
    ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;
    ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;
    root /var/www/html;
    location / {
        try_files \$uri \$uri/ =404;
    }
}
NGINX

systemctl restart nginx

# Install Ops Agent for monitoring
curl -sSO https://dl.google.com/cloudagents/add-google-cloud-ops-agent-repo.sh
bash add-google-cloud-ops-agent-repo.sh --also-install
```

> 💡 Make sure it’s executable: `chmod +x startup.sh`

---

## 🌍 Step 2: `main.tf`
```hcl
terraform {
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 6.0"
    }
  }
}

provider "google" {
  project = var.project_id
  region  = var.region
}

# Reserve static IP
resource "google_compute_address" "static_ip" {
  name   = "demo-web-static-ip"
  region = var.region
}

# Firewall: Allow HTTP
resource "google_compute_firewall" "allow_http" {
  name    = "allow-http-demo"
  network = "default"
  allow {
    protocol = "tcp"
    ports    = ["80"]
  }
  target_tags = ["http-server"]
}

# Firewall: Allow HTTPS
resource "google_compute_firewall" "allow_https" {
  name    = "allow-https-demo"
  network = "default"
  allow {
    protocol = "tcp"
    ports    = ["443"]
  }
  target_tags = ["https-server"]
}

# Compute Instance
resource "google_compute_instance" "demo_vm" {
  name         = "test-vm"
  machine_type = "e2-micro"
  zone         = var.zone

  boot_disk {
    initialize_params {
      image = "ubuntu-os-cloud/ubuntu-2404-noble-amd64-v20251021"
    }
  }

  network_interface {
    network = "default"
    access_config {
      nat_ip = google_compute_address.static_ip.address
    }
  }

  metadata = {
    startup-script = file("${path.module}/startup.sh")
  }

  tags = ["http-server", "https-server"]

  # Wait for startup script to complete (optional but helpful)
  timeouts {
    create = "10m"
    update = "10m"
  }
}
```

---

## ⚙️ Step 3: `variables.tf`
```hcl
variable "project_id" {
  description = "GCP Project ID"
  type        = string
}

variable "region" {
  description = "GCP Region"
  type        = string
  default     = "us-central1"
}

variable "zone" {
  description = "GCP Zone"
  type        = string
  default     = "us-central1-a"
}
```

---

## 📤 Step 4: `outputs.tf`
```hcl
output "public_ip" {
  value = google_compute_address.static_ip.address
  description = "Public IP of the demo web server"
}

output "instance_name" {
  value = google_compute_instance.demo_vm.name
}
```

---

## 🔄 Step 5: `cloudbuild.yaml` (GitHub → GCP CI/CD)
This file triggers **Terraform apply** on every `git push` to `main`.

```yaml
steps:
  # Authenticate Terraform
  - name: 'gcr.io/cloud-builders/gcloud'
    entrypoint: 'bash'
    args:
      - '-c'
      - |
        gcloud auth activate-service-account --key-file=$$TERRAFORM_SA_KEY
        gcloud config set project ${_PROJECT_ID}
    secretEnv: ['TERRAFORM_SA_KEY']

  # Initialize & Apply Terraform
  - name: 'hashicorp/terraform:1.9.0'
    args: ['init']

  - name: 'hashicorp/terraform:1.9.0'
    args: ['validate']

  - name: 'hashicorp/terraform:1.9.0'
    args: ['apply', '-auto-approve', '-var=project_id=${_PROJECT_ID}']

# Secrets
secrets:
  - kmsKeyName: projects/${_PROJECT_ID}/locations/global/keyRings/terraform/cryptoKeys/terraform-key
    secretEnv:
      TERRAFORM_SA_KEY: CiQAz...  # <-- REPLACE with encrypted SA key (see below)

# Substitutions (set in Cloud Build trigger)
substitutions:
  _PROJECT_ID: your-project-id-here  # Will be overridden by trigger
```

> 🔐 **Security Note**: The `TERRAFORM_SA_KEY` is an **encrypted service account key**. We’ll set this up next.

---

## 🔐 Step 6: Set Up GitHub → Cloud Build Integration

### A. Create a Terraform Service Account
```bash
# Create SA
gcloud iam service-accounts create terraform-sa \
  --display-name="Terraform Service Account"

# Grant roles
gcloud projects add-iam-policy-binding YOUR_PROJECT_ID \
  --member="serviceAccount:terraform-sa@YOUR_PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/compute.admin"

gcloud projects add-iam-policy-binding YOUR_PROJECT_ID \
  --member="serviceAccount:terraform-sa@YOUR_PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/iam.serviceAccountUser"

gcloud projects add-iam-policy-binding YOUR_PROJECT_ID \
  --member="serviceAccount:terraform-sa@YOUR_PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/monitoring.admin"

# Create key
gcloud iam service-accounts keys create terraform-sa-key.json \
  --iam-account=terraform-sa@YOUR_PROJECT_ID.iam.gserviceaccount.com
```

### B. Encrypt the Key with Cloud KMS (for Cloud Build)
```bash
# Create KMS keyring & key
gcloud kms keyrings create terraform --location=global
gcloud kms keys create terraform-key --keyring=terraform --location=global --purpose=encryption

# Encrypt the SA key
gcloud kms encrypt \
  --plaintext-file=terraform-sa-key.json \
  --ciphertext-file=terraform-sa-key.enc \
  --location=global \
  --keyring=terraform \
  --key=terraform-key

# Base64 encode for Cloud Build
base64 terraform-sa-key.enc
# Copy this output → paste into cloudbuild.yaml under TERRAFORM_SA_KEY
```

### C. Create Cloud Build Trigger (GitHub)
1. Go to **Cloud Build > Triggers**
2. Click **"Create Trigger"**
3. **Event**: Push to branch `main`
4. **Repository**: Connect your GitHub repo
5. **Build configuration**: `cloudbuild.yaml`
6. **Substitutions**:
   - `_PROJECT_ID` = `your-project-id`
7. Save

> ✅ Now, every `git push` to `main` will **redeploy your VM** via Terraform!

---

## 🚀 How to Use This Demo with a Client

1. **Show the GitHub repo** → "This is your infrastructure as code."
2. **Make a tiny change** (e.g., edit HTML in `startup.sh`).
3. **`git push`** → Cloud Build auto-runs.
4. **Show Cloud Build logs** → Terraform applies changes.
5. **Refresh browser** → New version live in <3 mins.
6. **Open Cloud Monitoring** → Show CPU, uptime, logs.

> 💡 You’ve just demonstrated:  
> ✅ **Virtualization** (VM)  
> ✅ **Network Automation** (firewall + static IP via code)  
> ✅ **Software Testing** (CI pipeline with validate step)  
> ✅ **Technical Support** (Ops Agent + Monitoring)

---

## 🧹 Cleanup (Destroy All)
```bash
terraform destroy -var="project_id=YOUR_PROJECT_ID"
# Also delete Cloud Build trigger & KMS key if no longer needed
```
---
---
---

You're encountering this error because **IAM policy constraints** in your GCP organization **explicitly forbid service account key creation** — a common and recommended security practice in enterprise environments.

> 🔒 **Error Explanation**:  
> Your GCP organization has the constraint [`constraints/iam.disableServiceAccountKeyCreation`](https://cloud.google.com/resource-manager/docs/organization-policy/org-policy-constraints#iam.disableServiceAccountKeyCreation) **enabled**, which blocks the creation of **user-managed keys** for service accounts.

---

## ✅ Recommended Solution: **Use Workload Identity Federation (No Keys!)**

Instead of creating a service account key (which is a security risk), authenticate Terraform in Cloud Build using **Workload Identity Federation** — Google’s **keyless authentication** method.

This is **more secure**, **compliant**, and **works even when key creation is disabled**.

---

## 🔧 Step-by-Step Fix: Authenticate Terraform via Workload Identity Federation

### ✅ Step 1: Enable Required APIs
```bash
gcloud services enable \
  iam.googleapis.com \
  iamcredentials.googleapis.com \
  cloudbuild.googleapis.com \
  cloudresourcemanager.googleapis.com
```

### ✅ Step 2: Grant Cloud Build Permission to Impersonate the Service Account

Allow Cloud Build to **act as** your Terraform service account:

```bash
gcloud iam service-accounts add-iam-policy-binding \
  terraform-sa@youai-sandbox.iam.gserviceaccount.com \
  --role="roles/iam.workloadIdentityUser" \
  --member="serviceAccount:youai-sandbox.iam.gserviceaccount.com[PROJECT_NUMBER]@cloudbuild.gserviceaccount.com"
```

> 💡 Replace `[PROJECT_NUMBER]` with your actual **project number** (find it via `gcloud projects describe youai-sandbox --format='value(projectNumber)'`).

Example:
```bash
gcloud iam service-accounts add-iam-policy-binding \
  terraform-sa@youai-sandbox.iam.gserviceaccount.com \
  --role="roles/iam.workloadIdentityUser" \
  --member="serviceAccount:youai-sandbox.iam.gserviceaccount.com/123456789012@cloudbuild.gserviceaccount.com"
```

### ✅ Step 3: Update `cloudbuild.yaml` to Use Keyless Auth

Replace your old `cloudbuild.yaml` with this **keyless version**:

```yaml
steps:
  # Step 1: Authenticate using Workload Identity Federation (no keys!)
  - name: 'gcr.io/cloud-builders/gcloud'
    entrypoint: 'bash'
    args:
      - '-c'
      - |
        gcloud auth configure-docker
        gcloud config set project ${_PROJECT_ID}

  # Step 2: Run Terraform with Application Default Credentials (ADC)
  - name: 'hashicorp/terraform:1.9.0'
    env:
      - 'CLOUDSDK_AUTH_CREDENTIAL_FILE_OVERRIDE='  # Clear any old creds
    args: ['version']

  - name: 'hashicorp/terraform:1.9.0'
    args: ['init']

  - name: 'hashicorp/terraform:1.9.0'
    args: ['validate']

  - name: 'hashicorp/terraform:1.9.0'
    args: ['apply', '-auto-approve', '-var=project_id=${_PROJECT_ID}']

options:
  # This enables Cloud Build to use its own identity + impersonation
  logging: CLOUD_LOGGING_ONLY

substitutions:
  _PROJECT_ID: youai-sandbox
```

> ✅ **No secrets, no keys, no KMS!**  
> Cloud Build uses its **own service account** and **impersonates** `terraform-sa` via IAM permissions.

### ✅ Step 4: Ensure Your Terraform Config Uses ADC

Your `main.tf` already uses the default provider — **no changes needed**! Terraform will automatically use Application Default Credentials (ADC), which Cloud Build provides.

### ✅ Step 5: (Optional) Restrict Cloud Build Permissions

For least privilege, grant **only necessary roles** to the Terraform service account:

```bash
# Minimal required roles
gcloud projects add-iam-policy-binding test-sandbox \
  --member="serviceAccount:terraform-sa@test-sandbox.iam.gserviceaccount.com" \
  --role="roles/compute.instanceAdmin.v1"

gcloud projects add-iam-policy-binding test-sandbox \
  --member="serviceAccount:terraform-sa@test-sandbox.iam.gserviceaccount.com" \
  --role="roles/iam.serviceAccountUser"

gcloud projects add-iam-policy-binding test-sandbox \
  --member="serviceAccount:terraform-sa@test-sandbox.iam.gserviceaccount.com" \
  --role="roles/monitoring.metricWriter"
```

> 🚫 **Do NOT grant `Owner` or `Editor`** — follow least privilege.

---

## ✅ Verify It Works

1. Commit and push your updated `cloudbuild.yaml` to GitHub.
2. Cloud Build trigger runs automatically.
3. Check logs: You should see Terraform applying **without key errors**.

---

## 🌟 Why This Is Better

| Approach               | Service Account Key | Workload Identity Federation |
|------------------------|---------------------|------------------------------|
| **Security**           | ❌ Long-lived secret | ✅ Short-lived, no secrets   |
| **Compliance**         | ❌ Often fails audit | ✅ Meets enterprise standards|
| **Works with org policy** | ❌ Blocked           | ✅ Allowed                   |
| **Maintenance**        | ❌ Rotate keys       | ✅ Zero key management       |

---

## 📚 References
- [Authenticating to Google Cloud in CI/CD](https://cloud.google.com/docs/authentication/ci-cd)
- [Workload Identity Federation for GitHub Actions](https://cloud.google.com/iam/docs/workload-identity-federation-with-github-actions) (similar concept)
- [Cloud Build service account permissions](https://cloud.google.com/build/docs/securing-builds/configure-access-for-cloud-build-service-account)
