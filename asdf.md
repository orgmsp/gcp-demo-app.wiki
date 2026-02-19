Implementing Google Cloud Armor (GCA) to protect VM-based applications behind a Load Balancer involves securing the edge of your network before traffic reaches your instances.

Here is a comprehensive guide to implementing Cloud Armor for your **Auth**, **MCP**, and **Frontend** services.

---

### 1. Architecture Overview

Cloud Armor attaches to the **Backend Service** of your Load Balancer, not directly to the VMs.

```mermaid
graph LR
    User((User)) -->|HTTPS| CA[Google Cloud Armor]
    CA -->|Filtered Traffic| GLB[Global HTTP(S) Load Balancer]
    GLB -->|URL Map Routing| BS1[Backend Service: Frontend]
    GLB -->|URL Map Routing| BS2[Backend Service: Auth]
    GLB -->|URL Map Routing| BS3[Backend Service: MCP]
    BS1 --> VM_Group1[VMs: Frontend]
    BS2 --> VM_Group2[VMs: Auth]
    BS3 --> VM_Group3[VMs: MCP]
```

**Prerequisites:**
*   **Load Balancer:** You must use a **Global HTTP(S) Load Balancer** (Layer 7) to utilize WAF features (OWASP rules, headers, cookies). *Note: Network LBs (Layer 4) support Cloud Armor but only for IP allow/deny lists.*
*   **Permissions:** `compute.securityPolicies.*`, `compute.backendServices.*`.
*   **Health Checks:** Your VMs must be passing LB health checks before enabling strict policies.

---

### 2. Implementation Steps

#### Step 1: Create Security Policies
You can create a single policy with multiple rules or separate policies for each app. **Separate policies per Backend Service** are recommended for granular control (e.g., Auth needs stricter rate limiting than Frontend).

**Option A: Using Console**
1.  Go to **Network Security** > **Cloud Armor**.
2.  Click **Create Policy**.
3.  Name it (e.g., `policy-frontend`).
4.  **Default Rule:** Set to **Allow** initially (to prevent locking yourself out). You will tighten this later.
5.  Click **Create**.

**Option B: Using gcloud (Recommended for IaC)**
```bash
# Create the policy
gcloud compute security-policies create policy-frontend \
    --description "Security policy for Frontend App"

# Create the policy for Auth (Stricter)
gcloud compute security-policies create policy-auth \
    --description "Security policy for Auth Service"
```

#### Step 2: Configure Rules (WAF & Access)

You need to add rules to these policies.

**1. Enable Preconfigured WAF Rules (OWASP)**
This protects against SQLi, XSS, etc.
```bash
gcloud compute security-policies rules update 1000 \
    --security-policy policy-frontend \
    --expression "evaluatePreconfiguredExpr('owasp-crs-v33-sqli')" \
    --action "deny-403" \
    --description "Block SQL Injection"
```
*Repeat for `xss`, `rce`, `lfi`, etc., or use the `owasp-crs-v33-stable` bundle.*

**2. Rate Limiting (Crucial for Auth)**
Prevent brute-force attacks on your login endpoint.
```bash
gcloud compute security-policies rules update 1001 \
    --security-policy policy-auth \
    --expression "rate('ip', 60, 60)" \
    --action "deny-403" \
    --description "Rate limit: 60 requests per minute per IP"
```

**3. IP Allow/Deny Lists**
If MCP is an internal service, restrict it to corporate IPs.
```bash
gcloud compute security-policies rules update 1002 \
    --security-policy policy-mcp \
    --src-ip-ranges "203.0.113.0/24" \
    --action "allow" \
    --description "Allow Corporate IP Range"
```

#### Step 3: Attach Policies to Backend Services
This is the critical link. You must identify the Backend Services created for your LB.

1.  Find your backend service names:
    ```bash
    gcloud compute backend-services list
    ```
2.  Update each backend service to use the specific policy:
    ```bash
    # Attach Frontend Policy
    gcloud compute backend-services update bs-frontend \
        --security-policy policy-frontend \
        --global

    # Attach Auth Policy
    gcloud compute backend-services update bs-auth \
        --security-policy policy-auth \
        --global
        
    # Attach MCP Policy
    gcloud compute backend-services update bs-mcp \
        --security-policy policy-mcp \
        --global
    ```

---

### 3. App-Specific Security Strategies

Since you have three distinct app types, tailor the rules:

| App Type | Risk Profile | Recommended Cloud Armor Config |
| :--- | :--- | :--- |
| **Frontend** | High Exposure | **OWASP CRS:** Enable full stable rule set.<br>**DDoS:** Enable Adaptive Protection.<br>**Geo:** Block countries where you have no users. |
| **Auth** | Critical | **Rate Limiting:** Strict limits on `/login`, `/register`.<br>**WAF:** Block common credential stuffing patterns.<br>**Headers:** Enforce specific User-Agent strings if using a mobile app. |
| **MCP** | Internal/API | **IP Whitelist:** Only allow traffic from Frontend LB or specific VPN IPs.<br>**Header Check:** Require a custom header (e.g., `X-Internal-Secret`) if possible (though better handled by mTLS).<br>**Body Size:** Limit JSON payload size to prevent DoS. |

---

### 4. Testing & Validation (Do Not Skip)

**⚠️ Warning:** If you set the default rule to "Deny" immediately, you will cut off all traffic including your own.

1.  **Use Preview Mode:**
    When creating rules, add the `--preview` flag. This logs the action as if it were enforced but actually allows the traffic.
    ```bash
    gcloud compute security-policies rules update 1000 \
        --security-policy policy-frontend \
        ... \
        --preview
    ```
2.  **Verify Logs:**
    Go to **Logging** > **Logs Explorer**. Filter by `resource.type="http_load_balancer"` and `jsonPayload.enforcedSecurityPolicy.name`.
    Check if legitimate traffic is being flagged.
3.  **Simulate Attacks:**
    *   **SQLi:** `curl -I https://your-lb-ip/?id=1' OR '1'='1` (Should return 403 if enforced).
    *   **Rate Limit:** Run a script to hit the Auth endpoint >60 times/minute.
4.  **Enforce:**
    Once logs look clean, update the rules to remove `--preview`.
    ```bash
    gcloud compute security-policies rules update 1000 --security-policy policy-frontend --no-preview
    ```
5.  **Set Default Deny (Lockdown):**
    Once confident, update the default rule (priority 2147483647) to Deny.
    ```bash
    gcloud compute security-policies rules update 2147483647 \
        --security-policy policy-frontend \
        --action "deny-403" \
        --description "Default Deny"
    ```

---

### 5. Monitoring & Alerting

Cloud Armor sends logs to Cloud Logging. You should create alerts.

1.  **Create Log-Based Metric:**
    *   Filter: `resource.type="http_load_balancer" jsonPayload.enforcedSecurityPolicy.action="deny"`
    *   Metric Type: Counter.
2.  **Create Alert Policy:**
    *   Trigger if count > 100 in 5 minutes (indicates an active attack).
    *   Notify via Email, Slack, or PagerDuty.
3.  **Dashboards:**
    *   Use the pre-built **Cloud Armor Security Dashboard** in GCP Monitoring to visualize attack vectors (Country, IP, Rule ID).

---

### 6. Best Practices Checklist

*   [ ] **Enable Adaptive Protection:** In the Cloud Armor policy settings, enable "Adaptive Protection" to automatically detect and mitigate Layer 7 DDoS attacks.
*   [ ] **Use Cloud CDN:** If your Frontend serves static assets, enable Cloud CDN on the Backend Service. Cloud Armor protects the CDN edge as well, saving VM resources.
*   [ ] **Manage via Terraform:** Security policies are configuration. Store them in Terraform/Deployment Manager to prevent drift.
*   [ ] **Exclude Health Checks:** Ensure your LB Health Check user-agents/IPs are not accidentally blocked by WAF rules (GCP usually handles this automatically, but verify custom IP deny lists).
*   [ ] **Recaptcha Enterprise:** For the **Auth** app, consider integrating Cloud Armor with reCAPTCHA Enterprise to challenge suspicious users instead of blocking them outright.

### Troubleshooting Common Issues
*   **403 Errors everywhere:** Check if the Default Rule is set to Deny before you added an Allow rule for your IP. Check Cloud Logging to see which Rule ID triggered the block.
*   **Health Checks Failing:** Ensure Cloud Armor isn't blocking the Google Health Check IP ranges. Usually, GCA exempts health checks, but custom IP deny lists might catch them.
*   **Latency Increase:** Cloud Armor adds minimal latency (<5ms), but complex custom rules or extensive WAF rule sets can add processing time. Monitor LB latency metrics.