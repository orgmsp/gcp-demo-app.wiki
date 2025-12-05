Below is a **step-by-step CLI guide** to implement the full demo environment described earlier—starting with your `gcloud compute instances create` command—but **enhanced** to include:

- A **reserved static public IP** (instead of hardcoding an ephemeral one),
- A **startup script** (`startup.sh`) that installs and runs a simple secure web app,
- **Firewall rules** for HTTP/HTTPS,
- Optional: **Cloud Monitoring agent** for technical support visibility.

> ⚠️ **Important**: You **cannot** assign an arbitrary public IP like `35.225.185.122` unless it’s **already reserved in your project**. We’ll show you how to reserve it first.

---

## ✅ Step 0: Prerequisites
1. Install and authenticate the [Google Cloud CLI](https://cloud.google.com/sdk/docs/install).
2. Set your project:
   ```bash
   gcloud config set project YOUR_PROJECT_ID
   ```
3. Enable required APIs:
   ```bash
   gcloud services enable \
     compute.googleapis.com \
     monitoring.googleapis.com \
     logging.googleapis.com
   ```

---

## 🔹 Step 1: Reserve a Static Public IP Address

> Replace `YOUR_STATIC_IP_NAME` (e.g., `demo-web-static-ip`) and choose a region (we’ll use `us-central1` to match your zone).

```bash
gcloud compute addresses create demo-web-static-ip \
  --region=us-central1 \
  --ip-version=IPV4
```

Now **get the assigned IP**:
```bash
STATIC_IP=$(gcloud compute addresses describe demo-web-static-ip \
  --region=us-central1 \
  --format='value(address)')
echo "Your static IP is: $STATIC_IP"
```

> ✅ **Note**: You’ll use `$STATIC_IP` in the VM creation command—not a hardcoded IP.

---

## 🔹 Step 2: Create the Startup Script (`startup.sh`)

This script will:
- Install Nginx (as a simple web server),
- Serve a demo page showing GCP metadata (proving it’s running in GCP),
- Enable HTTPS via self-signed cert (for demo purposes),
- Install the Cloud Monitoring agent.

Create `startup.sh` locally:

```bash
cat > startup.sh << 'EOF'
#!/bin/bash
# Install dependencies
apt-get update
apt-get install -y nginx ssl-cert

# Create a simple index page with instance metadata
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
<p><em>Deployed with automated infrastructure, testing, and monitoring.</em></p>
</body>
</html>
HTML

# Set up self-signed SSL (for HTTPS demo)
make-ssl-cert generate-default-snakeoil --force-overwrite
cp /etc/ssl/certs/ssl-cert-snakeoil.pem /etc/ssl/certs/nginx-selfsigned.crt
cp /etc/ssl/private/ssl-cert-snakeoil.key /etc/ssl/private/nginx-selfsigned.key

# Configure Nginx for HTTPS
cat > /etc/nginx/sites-available/default << NGINX
server {
    listen 80;
    listen [::]:80;
    root /var/www/html;
    index index.html;
    server_name _;
    location / {
        try_files \$uri \$uri/ =404;
    }
}
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;
    ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;
    root /var/www/html;
    index index.html;
    server_name _;
    location / {
        try_files \$uri \$uri/ =404;
    }
}
NGINX

# Restart Nginx
systemctl restart nginx

# Install Cloud Monitoring agent (for technical support visibility)
curl -sSO https://dl.google.com/cloudagents/add-google-cloud-ops-agent-repo.sh
bash add-google-cloud-ops-agent-repo.sh --also-install

# Done
echo "Startup script completed at $(date)" >> /var/log/startup.log
EOF
```

Make it executable (good practice):
```bash
chmod +x startup.sh
```

---

## 🔹 Step 3: Create Firewall Rules (Allow HTTP/HTTPS)

Your `--tags=http-server,https-server` only work if these firewall rules exist.

```bash
# Allow HTTP (port 80)
gcloud compute firewall-rules create allow-http-demo \
  --allow tcp:80 \
  --target-tags=http-server \
  --description="Allow HTTP traffic"

# Allow HTTPS (port 443)
gcloud compute firewall-rules create allow-https-demo \
  --allow tcp:443 \
  --target-tags=https-server \
  --description="Allow HTTPS traffic"
```

> 🔒 These are scoped to your project and only apply to VMs with matching tags.

---

## 🔹 Step 4: Create the VM with Static IP

Now launch the instance **using the reserved static IP**:

```bash
gcloud compute instances create test-vm \
  --zone=us-central1-a \
  --machine-type=e2-micro \
  --image=ubuntu-2404-noble-amd64-v20251021 \
  --image-project=ubuntu-os-cloud \
  --tags=http-server,https-server \
  --metadata-from-file=startup-script=startup.sh \
  --address=$STATIC_IP
```

> ✅ This assigns your reserved static IP to the VM.

---

## 🔹 Step 5: Verify the Deployment

1. **Get the public IP** (should match your reserved one):
   ```bash
   gcloud compute instances describe test-vm \
     --zone=us-central1-a \
     --format='value(networkInterfaces[0].accessConfigs[0].natIP)'
   ```

2. **Open in browser**:
   - HTTP: `http://<YOUR_STATIC_IP>`
   - HTTPS: `https://<YOUR_STATIC_IP>` (accept self-signed cert warning)

   You should see your demo page with instance name and zone!

3. **Check startup script logs** (SSH if needed):
   ```bash
   gcloud compute ssh test-vm --zone=us-central1-a --command="cat /var/log/startup.log"
   ```

4. **Verify Ops Agent is running** (for monitoring):
   ```bash
   gcloud compute ssh test-vm --zone=us-central1-a --command="sudo systemctl status google-cloud-ops-agent"
   ```

---

## 🔹 (Optional) Step 6: Set Up Cloud Monitoring Dashboard

1. Go to **[Cloud Monitoring > Dashboards](https://console.cloud.google.com/monitoring/dashboards)**
2. Click **“Create Dashboard”**
3. Add charts for:
   - CPU utilization (for `test-vm`)
   - Disk I/O
   - Uptime (via uptime checks)

> This demonstrates your **Technical Support** capability during the demo.

---

## 🧹 Cleanup (After Demo)

To avoid charges:
```bash
# Delete VM
gcloud compute instances delete test-vm --zone=us-central1-a --quiet

# Delete firewall rules
gcloud compute firewall-rules delete allow-http-demo allow-https-demo --quiet

# Release static IP
gcloud compute addresses delete demo-web-static-ip --region=us-central1 --quiet
```

---

## 💡 Summary of What This Achieves

| Your Service Area        | How It’s Demonstrated |
|--------------------------|------------------------|
| **Cloud & Virtualization** | e2-micro VM with Ubuntu, auto-configured via startup script |
| **Network Automation**   | Pre-created firewall rules + static IP reservation (IaC-ready) |
| **Software Testing**     | *(Add later via Cloud Build)* — but the app itself is testable via HTTP/HTTPS |
| **Technical Support**    | Ops Agent + Cloud Monitoring integration for real-time visibility |

> 🔜 **Next step for full demo**: Wrap this in a **Terraform script** or **Cloud Build pipeline** to show Infrastructure-as-Code and CI/CD.