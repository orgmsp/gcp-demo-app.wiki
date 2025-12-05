You can SSH into your Google Cloud VM **without using `gcloud`** in several secure and practical ways. Below are the most common methods — all of which work with your Ubuntu VM (`test-vm`) that was created with OS Login **disabled by default** (since you didn’t enable it).

> ✅ **Assumption**: Your VM has a **public IP** (which it does, via your static IP), and the **firewall allows SSH (port 22)** — but by default, GCP blocks SSH unless you configure it.

---

## 🔑 Step 0: Ensure SSH Access Is Allowed

By default, GCP **does not open port 22** unless you:
- Add an SSH firewall rule, **or**
- Use OS Login (which you aren’t)

### ➕ Add Firewall Rule for SSH (One-Time Setup)
```bash
gcloud compute firewall-rules create allow-ssh \
  --allow tcp:22 \
  --target-tags=ssh-access \
  --description="Allow SSH from anywhere"
```

Then **add the `ssh-access` tag** to your VM:
```bash
gcloud compute instances add-tags test-vm \
  --tags=ssh-access \
  --zone=us-central1-a
```

> 🔒 **Security tip**: Restrict source IP (e.g., `--source-ranges=203.0.113.0/24`) instead of allowing `0.0.0.0/0`.

---

## ✅ Method 1: Standard SSH with Username & Key (Recommended)

### Step 1: Generate an SSH key pair (if you don’t have one)
```bash
# On your local machine (Linux/macOS/Windows with WSL)
ssh-keygen -t rsa -b 4096 -C "your_email@example.com" -f ~/.ssh/gcp-demo-key
```
This creates:
- Private key: `~/.ssh/gcp-demo-key`
- Public key: `~/.ssh/gcp-demo-key.pub`

### Step 2: Add the **public key** to your VM

You have two options:

#### Option A: Add via `gcloud` (one-time, still uses gcloud but not for SSH)
```bash
gcloud compute instances add-metadata test-vm \
  --metadata ssh-keys="ubuntu:$(cat ~/.ssh/gcp-demo-key.pub)" \
  --zone=us-central1-a
```
> Since your image is Ubuntu, the default user is `ubuntu`.

#### Option B: Add via **startup script** (fully automated, no gcloud needed after deploy)
Update your `startup.sh` to accept your public key:
```bash
# Add this near the top of startup.sh
mkdir -p /home/ubuntu/.ssh
echo "YOUR_PUBLIC_KEY_HERE" >> /home/ubuntu/.ssh/authorized_keys
chown -R ubuntu:ubuntu /home/ubuntu/.ssh
chmod 700 /home/ubuntu/.ssh
chmod 600 /home/ubuntu/.ssh/authorized_keys
```
Then re-deploy or manually add it once.

### Step 3: SSH using standard `ssh` command
```bash
ssh -i ~/.ssh/gcp-demo-key ubuntu@YOUR_STATIC_IP
```

Example:
```bash
ssh -i ~/.ssh/gcp-demo-key ubuntu@35.225.185.122
```

✅ **No `gcloud` used during SSH!**

---

## ✅ Method 2: Use SSH Config (For Convenience)

Create `~/.ssh/config`:
```bash
Host gcp-demo
  HostName 35.225.185.122
  User ubuntu
  IdentityFile ~/.ssh/gcp-demo-key
  IdentitiesOnly yes
```

Then simply run:
```bash
ssh gcp-demo
```

---

## ✅ Method 3: Use GitHub Codespaces / Cloud Shell Alternative (Browser-Based)

If you want **zero local setup**, use **Google Cloud Shell** (but that’s still Google):

However, if you **truly cannot use any Google tool**, then **Method 1** is your best bet.

> ❌ You **cannot** use username/password SSH on GCP Ubuntu images — password auth is disabled by default.

---

## 🔒 Security Best Practices

1. **Never use `root` login** — use `ubuntu` user.
2. **Restrict SSH source IPs** in firewall (e.g., only your office/home IP).
3. **Rotate keys** periodically.
4. Consider **OS Login** (but that requires enabling it and uses IAM — and you wanted to avoid `gcloud`).

---

## 🚫 Why `ssh ubuntu@IP` Might Fail

| Issue | Fix |
|------|-----|
| `Permission denied (publickey)` | Public key not added to VM |
| `Connection timed out` | Firewall doesn’t allow port 22 |
| `Host key verification failed` | Run `ssh-keygen -R YOUR_IP` to clear old key |

---

## ✅ Summary: SSH Without `gcloud`

1. ✅ Open port 22 with a firewall rule (`allow-ssh`)
2. ✅ Add your **public SSH key** to the VM (via metadata or startup script)
3. ✅ Use standard `ssh -i key user@ip`

> Once set up, you **never need `gcloud` again** to SSH — just plain `ssh`.

