
### 👥 How to Add Team Members

#### ✅ Each team member must:
1. **Generate their own key pair** (if they don't have one):
   ```powershell
   # Windows PowerShell (OpenSSH)
   ssh-keygen -t rsa -b 4096 -C "name@company" -f ~/.ssh/gcp-team-key
   ```
   > 🔐 **Never share private keys**. Each person uses their own `gcp-team-key` (private) and shares only `gcp-team-key.pub` (public).

2. **Send you their public key** (`gcp-team-key.pub` content).

3. **You add their key to GCP metadata** (with `ubuntu:` prefix):
   ```powershell
   # Add one teammate's key
   $ teammatePub = Get-Content teammate-key.pub -Raw
   gcloud compute instances add-metadata test-vm --zone=us-central1-a `
     --metadata ssh-keys="ubuntu:$teammatePub"
   ```

   **Or add multiple keys at once** (one per line):
   ```powershell
   $ keys = @(
     "ubuntu:$(Get-Content alice-key.pub -Raw)".Trim(),
     "ubuntu:$(Get-Content bob-key.pub -Raw)".Trim(),
     "ubuntu:$(Get-Content carol-key.pub -Raw)".Trim()
   ) -join "`n"
   
   gcloud compute instances add-metadata test-vm --zone=us-central1-a `
     --metadata "ssh-keys=$keys"
   ```

4. **Team member connects** (using their private key):
   ```powershell
   ssh -i C:\path\to\their-private-key ubuntu@104.198.34.118
   ```

