**Important Architectural Note:**
In your previous prompt, you specified **VM apps** (Compute Engine). In this prompt, you specified **Pods**. **Pods** are specific to **Kubernetes (GKE)**. You cannot run Pods directly on raw Compute Engine VMs without an orchestration layer.

The diagram below assumes you are deploying to **Google Kubernetes Engine (GKE)**, which is the standard environment for "pods." Cloud Armor integrates with GKE via the **GKE Ingress** (which provisions a Global HTTP(S) Load Balancer).

### 1. High-Level Architecture Diagram

This diagram illustrates the flow of external traffic through Cloud Armor, into the Load Balancer, through the Ingress Controller, and finally to the Pods, including internal service-to-service communication.

```mermaid
flowchart TD
    subgraph Internet ["🌐 Internet / Users"]
        User((End User))
        Attacker((Malicious Actor))
    end

    subgraph GCP_Edge ["🛡️ GCP Edge Security"]
        direction TB
        CA[Google Cloud Armor<br/>WAF & DDoS Protection]
        GLB[Global HTTP(S) Load Balancer<br/>VIP: 34.x.x.x]
    end

    subgraph GKE_Cluster ["☸️ GKE Cluster (Regional)"]
        direction TB
        
        subgraph K8s_Network ["Kubernetes Network"]
            Ingress[GKE Ingress Controller<br/>Path Based Routing]
        end

        subgraph NS_Frontend ["Namespace: Frontend"]
            Svc_FE[Service: frontend-svc<br/>Port 80]
            Pod_FE1[Pod: frontend-1]
            Pod_FE2[Pod: frontend-2]
        end

        subgraph NS_Auth ["Namespace: Auth"]
            Svc_Auth[Service: auth-svc<br/>Port 8000]
            Pod_Auth1[Pod: auth-1]
            Pod_Auth2[Pod: auth-2]
        end

        subgraph NS_MCP ["Namespace: MCP"]
            Svc_MCP[Service: mcp-svc<br/>Port 9000]
            Pod_MCP1[Pod: mcp-1]
            Pod_MCP2[Pod: mcp-2]
        end
    end

    %% External Traffic Flow
    User -->|HTTPS Request| CA
    Attacker -->|Attack Traffic| CA
    CA -->|Filtered Traffic| GLB
    GLB -->|Forward to Backend Config| Ingress

    %% Ingress Routing
    Ingress -->|Path: /| Svc_FE
    Ingress -->|Path: /auth| Svc_Auth
    Ingress -->|Path: /api/mcp| Svc_MCP

    %% Service to Pod Load Balancing
    Svc_FE --> Pod_FE1
    Svc_FE --> Pod_FE2
    Svc_Auth --> Pod_Auth1
    Svc_Auth --> Pod_Auth2
    Svc_MCP --> Pod_MCP1
    Svc_MCP --> Pod_MCP2

    %% Internal Service Communication (East-West)
    Pod_FE1 -->|Internal Auth Check| Svc_Auth
    Pod_FE1 -->|Fetch Data| Svc_MCP
    
    %% Styling
    style CA fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    style GLB fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style Ingress fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style NS_Auth fill:#ffebee,stroke:#c62828,stroke-dasharray: 5 5
    style NS_MCP fill:#e3f2fd,stroke:#1565c0,stroke-dasharray: 5 5
```

---

### 2. Request Routing Flow

1.  **DNS Resolution:** User resolves `app.example.com` to the Global Load Balancer VIP.
2.  **Edge Inspection (Cloud Armor):**
    *   Traffic hits the Google Edge Network.
    *   **Cloud Armor** evaluates the request against security policies (IP lists, OWASP rules, Rate Limiting).
    *   *If Malicious:* Request is dropped (403) at the edge. **Never reaches your cluster.**
    *   *If Clean:* Traffic is forwarded to the Load Balancer.
3.  **Load Balancing & Ingress:**
    *   GCLB forwards traffic to the GKE Ingress controller based on the **URL Map**.
    *   `/` → Routes to `frontend-svc`.
    *   `/auth/*` → Routes to `auth-svc`.
    *   `/api/mcp/*` → Routes to `mcp-svc`.
4.  **Cluster Networking:**
    *   Kubernetes Services (kube-proxy/ipvs) load balance traffic to healthy **Pods**.
5.  **Internal Communication (East-West):**
    *   The **Frontend Pod** may need to talk to **Auth** (to validate tokens) or **MCP** (to get data).
    *   This traffic stays **inside the cluster VPC**. Cloud Armor **does not** see this traffic.

---

### 3. Implementation Configuration (GKE Specific)

To make Cloud Armor work with Pods, you use a Custom Resource Definition (CRD) called `BackendConfig`.

#### A. Define Cloud Armor Policy (GCP Level)
*First, create the policy in GCP (as shown in the previous guide).*
```bash
gcloud compute security-policies create policy-gke-app --description "GKE App Policy"
```

#### B. Kubernetes `BackendConfig`
This resource tells GKE to attach the Cloud Armor policy to the Load Balancer backend created for this Service.

```yaml
# backend-config-auth.yaml
apiVersion: cloud.google.com/v1
kind: BackendConfig
metadata:
  name: auth-backend-config
  namespace: auth
spec:
  securityPolicy:
    name: "policy-gke-app" # Name of the Cloud Armor Policy
  rateLimiting:
    rateLimitThreshold:
      count: 100
      intervalSec: 60
  connectionDraining:
    drainingTimeoutSec: 30
```

#### C. Kubernetes `Service`
Annotate the Service to use the BackendConfig.

```yaml
# service-auth.yaml
apiVersion: v1
kind: Service
metadata:
  name: auth-svc
  namespace: auth
  annotations:
    beta.cloud.google.com/backend-config: '{"default": "auth-backend-config"}'
spec:
  selector:
    app: auth
  ports:
    - port: 80
      targetPort: 8000
```

#### D. Kubernetes `Ingress`
Defines the routing rules.

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: main-ingress
  annotations:
    kubernetes.io/ingress.global-static-ip-name: "my-static-ip"
    networking.gke.io/managed-certificates: "my-cert"
spec:
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /auth
            pathType: Prefix
            backend:
              service:
                name: auth-svc
                port:
                  number: 80
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-svc
                port:
                  number: 80
```

---

### 4. Security Gap: Internal (East-West) Traffic

**Critical Observation:** Cloud Armor only protects **North-South** traffic (Internet → LB → Pod). It does **not** protect traffic between pods (e.g., Frontend → Auth).

If an attacker compromises the **Frontend Pod**, they can attack the **Auth Pod** directly, bypassing Cloud Armor.

**Recommendation for Final Deployment:**
Implement **Kubernetes Network Policies** to secure internal traffic.

```yaml
# network-policy-auth.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-except-frontend
  namespace: auth
spec:
  podSelector: {} # Select all pods in auth namespace
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              name: frontend # Only allow traffic from frontend namespace
        - podSelector:
            matchLabels:
              app: frontend
      ports:
        - protocol: TCP
          port: 8000
```

### 5. Summary of Deployment Layers

| Layer | Component | Responsibility | Tool |
| :--- | :--- | :--- | :--- |
| **Edge** | Cloud Armor | DDoS, WAF, IP Blocking, Rate Limiting | GCP Console / gcloud |
| **Transport** | Global LB | SSL Termination, Routing | GCP Ingress |
| **Cluster Entry** | Ingress Controller | Path-based routing to Services | GKE Ingress |
| **Service** | K8s Service | Load balancing to Pods | kube-proxy |
| **Workload** | Pods | Application Logic | Docker/Container |
| **Internal** | Network Policy | Pod-to-Pod segmentation | Calico / Cilium |

This architecture ensures your **Auth** and **MCP** services are shielded from the public internet by Cloud Armor, while internal communication is restricted via Kubernetes Network Policies.