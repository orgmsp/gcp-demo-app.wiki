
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
