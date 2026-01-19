---

## 🛠️ Incident Summary: GCP VM + Static IP + SSH Access via Terraform

### 🔍 What Happened
We attempted to manage an existing GCP VM (`test-vm`) and static IP (`test-static-ip`) using Terraform, but encountered several issues due to **state drift** and **missing resource imports**:

1. **Static IP Recreation**:  
   Terraform tried to create a `google_compute_address` named `test-static-ip`, but since it already existed in GCP (and wasn’t imported), Terraform first **destroyed** the existing IP and **recreated** it—resulting in a **new public IP address** (`104.198.34.118`).

2. **SSH Access Lost**:  
   The VM’s `metadata.ssh-keys` was not declared in Terraform config, so during update, Terraform **removed the SSH key**, causing `Permission denied (publickey)` on login.

3. **Machine Type Update Blocked**:  
   Changing from `e2-micro` → `e2-medium` required stopping the VM, but Terraform refused without explicit permission.

---

### ✅ Fixes Applied

#### 1. **Allowed VM Stop for Machine Type Change**
Added to `google_compute_instance.demo_vm`:
```hcl
allow_stopping_for_update = true
```

#### 2. **Restored SSH Key via Metadata**
Included SSH public key in instance metadata:
```hcl
metadata = {
  ssh-keys = "ubuntu:${file("/path/to/gcp-demo-key.pub")}"
}
```
> 💡 Ensure the `.pub` file exists (generate with `ssh-keygen -y -f private_key > public_key.pub`).

#### 3. **Fixed Firewall Rule Source**
Updated SSH firewall rule to use **operator’s public IP** (not VM’s old IP):
```hcl
source_ranges = ["<YOUR_PUBLIC_IP>/32"]  # e.g., "203.0.113.42/32"
```

#### 4. **Ensured Static IP Stability**
Although the IP changed once (`→ 104.198.34.118`), it is now **reserved and managed by Terraform**, so it will **not change again**.

---

### 📌 Key Lessons & Best Practices

| Issue | Prevention |
|------|-----------|
| **IP address changed unexpectedly** | Always **import existing resources** before managing them:<br>`terraform import google_compute_address.static_ip projects/.../addresses/test-static-ip` |
| **SSH keys removed** | Declare all desired metadata in Terraform—omitted keys are **deleted**. |
| **VM update blocked** | Use `allow_stopping_for_update = true` when changing machine type or service accounts. |
| **Firewall misconfiguration** | Never use VM IPs as `source_ranges`; use **your local public IP**. |

---

### ✅ Final State
- VM: `test-vm` running on `e2-medium`
- Public IP: `104.198.34.118` (static, reserved as `test-static-ip`)
- SSH access: Works with `gcp-demo-key`
- Web server: Accessible on ports 80/443
- Fully managed by Terraform with no drift

---

> ℹ️ **Note**: Going forward, **all infrastructure changes must be made via Terraform only**—avoid manual changes in GCP Console to prevent state drift.

--- 